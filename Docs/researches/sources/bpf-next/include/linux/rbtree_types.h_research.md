# Research: sources/bpf-next/include/linux/rbtree_types.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rbtree_types.h`
Structure-only header for rb-node/root variants and their initializers. It establishes the memory layout for plain, cached-leftmost, and linked rbtrees; the main study note is that helper APIs elsewhere assume these exact layouts and the node alignment.
