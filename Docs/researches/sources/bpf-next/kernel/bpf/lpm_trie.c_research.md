# Research: sources/bpf-next/kernel/bpf/lpm_trie.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/lpm_trie.c`
- Implements `BPF_MAP_TYPE_LPM_TRIE`: longest-prefix-match lookup structure for prefix keys, using explicit nodes plus “intermediate” routing nodes without values.
- Key symbols: `struct lpm_trie_node`, `struct lpm_trie`, `__longest_prefix_match()`, `trie_lookup_elem()`, `trie_update_elem()`, `trie_delete_elem()`, `trie_get_next_key()`, `trie_map_ops`. Uses RCU for readers, `rqspinlock_t` for updates, and `bpf_mem_alloc` for node storage.
- Risks/study notes: insertion/deletion invariants around intermediate nodes are the core correctness point; prefix comparison is optimized with BE word loads and unaligned-access configuration branches; `get_next_key` uses postorder traversal, so iteration order is intentionally “most specific first,” not insertion order.
