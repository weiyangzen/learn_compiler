# Research: sources/bpf-next/drivers/md/bcache/bset.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/md/bcache/bset.c`
- Implementation of bcache key/bset mechanics: debug validation, keylist memory management, extent trimming, compressed auxiliary search tree construction, insertion/merge rules, btree iteration, and bset sorting/mergesort.
- Key symbols: `bch_bset_build_written_tree()` and `make_bfloat()` build the compressed lookup tree; `bch_btree_insert_key()` handles merge/overwrite insertion logic; `__bch_bset_search()` chooses between linear, lookup-table, and compressed-tree search; `btree_mergesort()` and `bch_btree_sort_*()` compact/sort nodes.
- Risks/study notes: this is one of the densest correctness/performance areas in bcache, with delicate pointer arithmetic around variable-length keys and cacheline-indexed search trees; failed compressed-key cases fall back via `exponent == 127`; debug builds can panic on ordering/overlap invariants, which signals how central these assumptions are.
