# Retrieval-Augmented Generation (RAG) Systems: Concepts, Techniques, and Real-World Applications

**A Research Report**
*Prepared July 2026*

---

## Executive Summary

Retrieval-Augmented Generation (RAG) has become the default architecture for AI applications that must answer questions using private, proprietary, or fast-changing information. Rather than relying solely on knowledge frozen at training time, a RAG system retrieves relevant material from an external knowledge base at the moment of the query and feeds it to a language model as grounding context. This report explains why RAG matters, surveys the major retrieval techniques that power modern systems, examines how those techniques improve the quality of generated responses, and presents case studies from financial services, customer support, and legal research. It closes by proposing a novel, underexplored application of RAG: a hyperlocal "civic twin" assistant that helps ordinary residents understand how municipal government decisions affect their specific street, property, or household.

---

## 1. Introduction: Why RAG Matters

Large language models (LLMs) are trained on a fixed snapshot of text and therefore carry three structural weaknesses: their knowledge has a cutoff date, they cannot see private or proprietary data, and they can produce fluent but incorrect statements — commonly called hallucinations — because nothing forces their output to be tied to a verifiable source. Retrieval-Augmented Generation addresses all three problems by separating the knowledge store from the model itself. Instead of trying to make a model "remember" everything through retraining, a RAG pipeline searches a curated collection of documents at query time, retrieves the most relevant passages, and inserts them into the model's prompt so the generated answer is grounded in real, checkable material.

This separation has practical benefits that explain RAG's rapid enterprise adoption. Because the knowledge base can be updated independently of the model, answers stay current without the cost and delay of retraining. Because the model is working from specific retrieved passages, it can cite its sources, which matters enormously in regulated industries such as finance, law, and healthcare. And because retrieval narrows the model's attention to a small, relevant slice of a much larger corpus, RAG systems can operate over proprietary knowledge bases — internal wikis, product manuals, contracts, research archives — that were never part of any model's training data and often cannot be, for reasons of confidentiality.

By 2026, industry analysts describe RAG as having moved from experimental novelty to production-critical infrastructure, with enterprises reporting that a substantial share of their generative-AI use cases (commonly cited in the range of 30–60 percent) are best served by retrieval-augmented approaches rather than fine-tuning or plain prompting.

---

## 2. How a RAG Pipeline Works

At a high level, a RAG system consists of three stages:

1. **Indexing (offline).** Source documents — PDFs, wikis, databases, transcripts, support tickets, and so on — are collected, cleaned, and split into smaller passages called chunks. Each chunk is converted into a numerical vector (an embedding) that captures its meaning, and these vectors are stored in a searchable index, typically a vector database.
2. **Retrieval (at query time).** When a user asks a question, the system converts the query into the same vector space and searches the index for the chunks most relevant to it, often combining multiple search strategies and reordering the results for precision.
3. **Augmented Generation.** The retrieved chunks are inserted into the prompt alongside the user's question, and the language model generates a final answer that is expected to draw on — and often cite — that retrieved material.

The quality of the final answer depends on every stage in this chain, but industry experience through 2025–2026 has converged on a clear finding: the retrieval step, not the generation step, is where most RAG systems fail. Analyses of production deployments suggest that when a RAG system produces a wrong or poorly grounded answer, the failure traces back to retrieval — the wrong documents were found, or the right ones were missed — far more often than it traces back to the language model misusing correct context.

---

## 3. Data Retrieval Techniques

RAG has evolved well beyond a single vector-similarity lookup. The following techniques represent the main tools available to system designers today.

### 3.1 Semantic (Vector) Search
The foundational technique: documents and queries are embedded into a shared vector space, and retrieval is performed by finding the passages whose embeddings are closest to the query's embedding. This approach captures meaning and paraphrase rather than exact wording, which is its major advantage over older keyword search — but it can miss exact terms, product codes, names, or numbers that keyword matching would catch easily.

### 3.2 Keyword and Hybrid Search
To address the weaknesses of pure semantic search, most production systems now combine vector search with traditional keyword-based retrieval (such as BM25) and merge the two result sets. This hybrid approach is consistently reported to outperform either method alone, particularly on noisy, jargon-heavy enterprise data where exact term matches matter as much as conceptual similarity.

### 3.3 Reranking
Because an initial retrieval pass often returns dozens of loosely relevant chunks, many systems add a second-stage reranker — typically a smaller, more precise model — that reorders the candidates and keeps only the handful most likely to answer the question. Rerankers trade a small amount of latency for a meaningful gain in precision, and the "hybrid search plus rerank" pattern is widely regarded as offering the best balance of quality and cost for most production use cases.

### 3.4 Chunking Strategy
How documents are split matters as much as how they are searched. Naive fixed-length chunking frequently cuts sentences or ideas in half, producing passages that are hard for either the retriever or the model to use well. Semantic chunking — which uses embedding similarity to detect natural topic boundaries and creates chunks that can each stand on their own as an answer to some question — has become a best practice for reducing this class of retrieval failure.

### 3.5 Knowledge-Graph and Graph-Augmented Retrieval (GraphRAG)
Standard RAG retrieves isolated, flat text passages, which struggles with questions that require connecting facts across multiple documents (multi-hop reasoning). GraphRAG addresses this by retrieving structured subgraphs of entities and relationships rather than plain text chunks, enabling questions such as "which downstream systems are affected if this component changes" that require following a chain of relationships rather than matching a single query to a single passage. Legal and regulatory applications in particular have adopted graph-based and case-based reasoning extensions to better capture the hierarchical structure of statutes and precedent.

### 3.6 Agentic and Multi-Agent RAG
The newest pattern treats retrieval not as a single fixed step but as a task an autonomous agent plans and executes — deciding what to search for, issuing multiple queries, evaluating whether the results are sufficient, and iterating if they are not. Multi-agent variants assign specialized agents to planning, searching, reasoning, and coordination roles. This approach is more expensive and slower than a single-pass retrieval, but is considered worthwhile for complex, multi-step questions or in domains such as law, medicine, and finance where accuracy is non-negotiable.

### 3.7 Multimodal Retrieval
Beyond text, modern RAG systems increasingly index and retrieve images, audio, video, and tabular data alongside prose, allowing a single query to draw on a maintenance photo, a sensor log, and a technical manual at once.

---

## 4. How Retrieval Techniques Improve Generation

Each of the techniques above ultimately serves one of a few goals that directly improve the quality of the model's output:

- **Reducing hallucination.** When a model has real, relevant text in front of it, it has something concrete to draw from instead of filling gaps with plausible-sounding invention. Better retrieval — through hybrid search, reranking, and better chunking — means the model is less likely to be handed irrelevant or misleading context in the first place, which is the leading cause of hallucinated RAG answers.
- **Keeping answers current.** Because the knowledge base can be updated independently of the model, a RAG system's answers reflect the latest version of a policy, price list, or regulation without any retraining.
- **Enabling citations and traceability.** Because the model's answer is built from specific retrieved passages, systems can surface those passages as sources, letting a user verify a claim — a feature that matters enormously in regulated or high-stakes settings.
- **Supporting multi-hop and structured reasoning.** Graph-augmented and agentic retrieval let systems answer questions that a single flat text search cannot, by explicitly modeling relationships between entities or by iteratively refining what to search for.
- **Controlling cost and scale.** Because retrieval narrows a huge corpus down to a small relevant slice before generation, RAG systems avoid the far larger expense of retraining a model on the full corpus every time the underlying data changes.

None of this is automatic, however. Studies of domain-specific RAG deployments — for example, in ophthalmology consumer health question answering — found that adding RAG substantially improved factual accuracy and source attribution compared to an LLM alone, but also introduced new failure modes: the model sometimes ignored the best-ranked retrieved document in favor of a worse one, or was thrown off by irrelevant material that the retriever had failed to filter out. In other words, RAG shifts and reduces error, but does not eliminate it — the quality of the retrieval and the model's ability to use retrieved context well both remain open engineering problems.

---

## 5. Case Studies

### 5.1 Klarna — Customer Support at Scale
The Swedish fintech Klarna, in partnership with OpenAI, built a RAG-style customer-service assistant that launched in February 2024. Within its first month it handled 2.3 million customer conversations — about two-thirds of Klarna's total support volume — doing work Klarna estimated was equivalent to roughly 700 full-time agents, while cutting typical resolution time from about 11 minutes to under 2. The system worked in more than 35 languages and was reported to match human agents on customer satisfaction while reducing repeat inquiries. Klarna's own account of the build emphasizes that the "recipe" behind the assistant combined a vector database, a unified knowledge graph, memory, and orchestration agents, with the mix tuned to the kinds of questions the business actually received (for instance, weighting the knowledge graph more heavily when most queries concerned order status). By late 2025 Klarna reported the assistant's effective capacity had grown to the equivalent of roughly 853 agents and about $60 million in annual savings — though the company also later rebalanced toward a hybrid human-plus-AI model after learning that some customers still wanted the option of a human agent, an instructive reminder that deployment success involves organizational and customer-experience design, not retrieval architecture alone.

### 5.2 Morgan Stanley — Internal Knowledge and Content Generation
Morgan Stanley Wealth Management built an internal assistant, later paired with a meeting-summary tool called Debrief and a research tool called AskResearchGPT, to give financial advisors fast, grounded access to a proprietary library that has grown to include tens of thousands of research reports and hundreds of thousands of internal documents. Advisors ask natural-language questions and receive synthesized, cited answers instead of manually searching archives. The firm reports document-retrieval efficiency rising from roughly 20 percent to 80 percent, adoption above 98 percent among wealth-management advisor teams, and time savings of roughly 30 minutes of administrative work per client meeting. Notably, Morgan Stanley's own engineering team has described arriving at a RAG architecture through trial and error — building a working retrieval-grounded assistant before the term "RAG" was in common use — and then investing heavily in human evaluation, since automated similarity metrics alone proved unable to tell them whether an answer was actually useful to a financial advisor. This case illustrates RAG's value for internal knowledge work and structured content generation (meeting notes, draft client emails) as much as for external-facing chat.

### 5.3 Legal Research — A Cautionary Case Study
Legal information providers such as LexisNexis, Thomson Reuters (Westlaw), and Bloomberg Law have all adopted RAG specifically to reduce the well-publicized problem of AI-generated legal citations to cases that do not exist. Independent academic evaluation, however, found that even these RAG-grounded, purpose-built legal tools continued to hallucinate at meaningful rates — one widely cited study found error rates in the range of roughly 17 percent for Lexis+ AI and over 30 percent for Westlaw's AI-assisted research tool on certain query types. The researchers' central finding is instructive for this report's broader argument: RAG substantially reduces, but does not eliminate, hallucination, and the retrieval step's quality — not just the presence of retrieval at all — determines how much benefit a system actually delivers. This has pushed the legal sector toward more structured retrieval methods, including graph-based and case-based reasoning approaches that better capture the hierarchical relationships between statutes, regulations, and precedent, rather than treating case law as an undifferentiated pool of text chunks.

### 5.4 Cross-Case Takeaways
Together these cases suggest a consistent pattern: RAG delivers its largest, most reliable gains in high-volume, well-scoped, internally-documented domains (Klarna's order-status and account questions, Morgan Stanley's proprietary research library) and its benefits shrink — while the cost of remaining errors grows — in domains marked by adversarial stakes, ambiguous or open-ended questions, and consequences for being wrong (legal citations that end up in a court filing). This is a strong argument for matching the sophistication of the retrieval architecture (hybrid search, reranking, graph structure, agentic verification) to the stakes of the domain, rather than treating "add RAG" as a single, uniform fix.

---

## 6. Limitations and Open Challenges

Several challenges recur across the case studies and the broader literature:

- **Retrieval is the dominant failure point.** Analyses of production RAG systems consistently find that most failures originate in retrieval — wrong or missing documents — rather than in the generation step itself.
- **Governance and data quality gate everything downstream.** A RAG system is only as good as the knowledge source it draws from; ungoverned, stale, or poorly structured source material limits output quality no matter how good the model is.
- **Evaluation is hard.** Multiple case studies (Morgan Stanley, Bloomberg Law) describe discovering that simple automated similarity metrics do not reliably predict whether an answer is actually useful or correct, forcing teams toward slower, more expensive human-in-the-loop evaluation.
- **Model behavior with retrieved context is imperfect.** Models sometimes ignore the best available retrieved evidence or are misled by irrelevant retrieved passages, so improving the retriever does not automatically translate one-for-one into better answers.
- **Deployment is a sociotechnical problem, not just a technical one.** Klarna's later shift back toward a hybrid human-AI support model shows that even a technically successful RAG deployment must be paired with attention to customer preference and escalation paths.

---

## 7. A Proposed Novel Application: The "Civic Twin" — Hyperlocal Government Transparency Assistant

Most current RAG deployments concentrate in a small number of domains: enterprise customer support, internal knowledge management, and professional research tools for finance, law, and medicine. A comparatively unexplored application is **local government and civic transparency for ordinary residents** — despite the fact that municipal decision-making is exactly the kind of fragmented, document-heavy, low-searchability domain RAG is well suited for.

**The problem.** Zoning changes, city council votes, school-board budgets, utility-rate filings, and local ordinances are almost always published as scattered PDFs, meeting-minute archives, and legal notices that are technically public but practically inaccessible to the residents they affect most. A homeowner cannot easily find out how a proposed rezoning three blocks away will affect their property value, whether a new ordinance changes their permit requirements, or which city council members voted for a tax increase that shows up on their bill. This information gap contributes to low civic participation not because people don't care, but because the retrieval cost of finding relevant, address-specific information is too high.

**The proposed system — a "Civic Twin."** A RAG assistant that:

1. Indexes a municipality's meeting minutes, zoning maps, budget documents, ordinance text, permit records, and council voting history, using a graph-augmented retrieval layer (Section 3.5) to model relationships between properties, districts, agenda items, and votes rather than treating each document as an isolated chunk.
2. Lets a resident register their address once, and then ask natural questions — "How would the rezoning on Tuesday's agenda affect my block?" or "Did my council member vote for the water-rate increase, and why?" — with the system automatically retrieving and cross-referencing only the documents relevant to that resident's specific district, property, and representatives.
3. Uses agentic, multi-step retrieval (Section 3.6) for genuinely complex civic questions that require connecting several documents — for example, tracing how a budget line item relates to a specific capital project and the contractor awarded it — while citing every source, since public trust in this application depends entirely on verifiability.
4. Proactively surfaces relevant upcoming agenda items to residents based on their address, turning a system that is currently only reactive (you must already know to search) into one that lowers the cost of civic awareness itself.

**Why this is underexploited.** Municipal governments are numerous, individually small, and have neither the budget nor the incentive structure of Klarna, Morgan Stanley, or Bloomberg Law to build such a system commercially; existing civic-tech efforts have mostly focused on document search or bill-tracking at the state and federal level rather than hyperlocal, address-linked retrieval at the municipal level. A shared, multi-tenant RAG platform — potentially built once and licensed cheaply to many municipalities, similar to how some civic-tech nonprofits already operate — could make this feasible at a fraction of the cost of a bespoke enterprise deployment, while directly addressing a documented gap between the volume of public civic data and the public's practical ability to use it.

**Risks to design around**, informed directly by this report's case studies: the legal-sector experience (Section 5.3) shows that even purpose-built RAG systems in document-heavy, high-stakes domains still hallucinate at troubling rates, so a civic version would need conservative citation requirements, clear confidence signaling, and an explicit "this is not legal advice, verify with the city clerk" framing; and Morgan Stanley's experience shows that human evaluation, not just automated metrics, is necessary to know whether the system is actually giving residents accurate, useful answers before it is trusted at scale.

---

## 8. Conclusion

Retrieval-Augmented Generation has matured from a research technique into standard architecture for any AI application that must reason over private, current, or high-stakes information. Its power comes from decoupling what a model *is* from what it can *know*: retrieval, not retraining, is what keeps a RAG system current, traceable, and grounded. The technique's real-world track record — from Klarna's high-volume customer support, to Morgan Stanley's advisor-facing research tools, to the legal industry's still-imperfect fight against hallucinated citations — shows both its genuine value and its real limits: retrieval quality, not model quality, is usually the bottleneck, and no amount of clever generation compensates for a poorly governed or poorly structured knowledge base. Extending RAG's proven strengths — grounding, citation, and freshness — into underserved, document-heavy public domains such as hyperlocal civic transparency represents a promising direction where the technology's core advantages map unusually well onto an unmet public need.

---

## References

- Atlan. (2026). *What Is RAG? How Retrieval-Augmented Generation Works in 2026.*
- Aegis Softtech. (2026). *What Is Retrieval Augmented Generation? A Guide for 2026.*
- Lushbinary. (2026). *RAG Production Guide 2026: Retrieval-Augmented Generation.*
- Nerd Level Tech. (2026). *The Complete Guide to RAG: Building Retrieval-Augmented Generation Systems 2026.*
- Techment. (2026). *RAG in 2026: How Retrieval-Augmented Generation Works for Enterprise AI.*
- Signity Solutions. (2026). *10 Real-World Examples of Retrieval Augmented Generation.*
- Lucent Innovation. (2026). *Identifying the Right RAG Use Cases for Your Enterprise.*
- Upadhyay, S., Thakur, N., Pradeep, R., Craswell, N., Campos, D., & Lin, J. (2025). *Overview of the TREC 2025 Retrieval Augmented Generation (RAG) Track.*
- Salemi, A., Maddipatla, M., & Zamani, H. (2025). *CIIR@LiveRAG 2025: Optimizing Multi-Agent Retrieval Augmented Generation through Self-Training.*
- Analytics Magazine / INFORMS. (2024). *Decoding Klarna's $40 Million AI Secret: 3 Steps to Enterprise AI Success.*
- Twig. (2026). *Klarna AI Saved $40M on Support — Then Walked It Back.*
- OpenAI. (2025). *Morgan Stanley Uses AI Evals to Shape the Future of Financial Services.*
- AI Expert Network. (2025). *Case Study: AI at Morgan Stanley – Reshaping the Future of Financial Services.*
- Scale AI. (2025). *AI Evals in Practice with Morgan Stanley — Human in the Loop.*
- Klover.ai. (2025). *Morgan Stanley's AI Strategy: Analysis of AI Dominance in Financial Services.*
- University of San Diego Legal Research Center. (2026). *Generative AI Tools on Lexis, Westlaw, and Bloomberg.*
- University of Michigan Law Library. (2026). *AI Tools & Resources — Generative AI.*
- Cambridge Core / International Journal of Legal Information. (2025). *Evaluating AI in Legal Operations: A Comparative Analysis of Accuracy, Completeness, and Hallucinations.*
- Stanford Law School. (2024). *Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools.*
- Tricky Wombat. (2026). *AI in Legal Practice Is Broken.*
- National Center for Biotechnology Information (NCBI). (2025). *Enhancing Large Language Models with Domain-Specific Retrieval Augmented Generation: A Case Study on Long-Form Consumer Health Question Answering in Ophthalmology.*
