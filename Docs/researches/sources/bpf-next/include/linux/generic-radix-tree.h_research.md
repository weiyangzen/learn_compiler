# Research: sources/bpf-next/include/linux/generic-radix-tree.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/generic-radix-tree.h`
Purpose: typed wrapper API for a simple page-granularity sparse array/radix tree (`genradix`). Key symbols/configuration: `GENRADIX()`/`DEFINE_GENRADIX()`, pointer/alloc/prealloc helpers, iterator APIs, depth/offset calculation, and the internal tagged root encoding of pointer+depth. Dependencies/integration: depends on page-size assumptions, `kzalloc`-allocated nodes, and compile-time type tricks via zero-length arrays/`typeof`. Risks/study notes: object size must not exceed `GENRADIX_NODE_SIZE`; offset math for non-power-of-two element sizes and the root pointer-depth packing are the main implementation details to verify in corresponding `.c` code.
