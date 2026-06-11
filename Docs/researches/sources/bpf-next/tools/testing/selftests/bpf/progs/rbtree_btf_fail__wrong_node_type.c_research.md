# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_btf_fail__wrong_node_type.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_btf_fail__wrong_node_type.c`
Purpose: BTF load failure where `__contains` points at a field that is not `struct bpf_rb_node`. The file uses `struct bpf_list_node node` inside `node_data`, then declares an rb_root containing it. Integration role is negative metadata validation for intrusive container declarations.
