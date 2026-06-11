# Research: sources/bpf-next/include/linux/maple_tree.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/maple_tree.h`
This is the public/core interface for Maple Tree, Linux’s RCU-aware adaptive range tree. It exposes dense internal layout constants, node/metadata structs (`maple_range_64`, `maple_arange_64`, `maple_node`, `maple_tree`, `ma_state`, `ma_wr_state`), initialization macros (`MTREE_INIT`, `MA_STATE`), and the full normal plus advanced API (`mtree_*`, `mas_*`, iterators, debugging helpers).
Dependencies are substantial: kernel core types, RCU, spinlocks, debug config, and external Rust bindings are explicitly called out in the `MA_STATE` comment. Integration role is broad across MM and other range-index users; study notes are to start with the public `mtree_*` API, then `ma_state`, then node encoding comments; major risks are pointer bit-stealing, lock/RCU mode interactions, CONFIG-sensitive layout changes, and the fact that several fields/macros are effectively ABI to non-C consumers.
