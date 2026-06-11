# Research: sources/bpf-next/tools/testing/radix-tree/regression1.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/regression1.c`
Purpose: reproduces a historical RCU lookup hang involving item movement to the root and a stale slot at index 0. Key symbols are the local `struct page`, `find_get_pages()`, `page_free()/page_rcu_free()`, `regression1_fn()`, and `regression1_test()`, depending on radix-tree APIs, RCU, pthread barriers, and mutex-protected pseudo-refcounts. Integration role: one thread churns inserts/deletes while another repeatedly performs `xas_for_each()`-based page lookup to ensure retries break the deadlock case; risk is that the test intentionally omits real refcounting and relies on long stress loops for failure exposure. Study note: `find_get_pages()` uses `xas_reload()` and `xas_reset()` to emulate kernel lookup/retry behavior.
