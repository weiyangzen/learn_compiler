# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_btf_fail__add_wrong_type.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_btf_fail__add_wrong_type.c`
Purpose: BTF/type mismatch failure case where the tree root declares `__contains(node_data, node)` but insertion uses `node_data2` with a different layout. `less2()` matches the wrong type on purpose. Study note: this is about static BTF/containment checking, not runtime tree behavior.
