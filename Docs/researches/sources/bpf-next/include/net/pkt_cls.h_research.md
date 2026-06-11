# Research: sources/bpf-next/include/net/pkt_cls.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/pkt_cls.h`
- Purpose: major classifier/action frontend header for traffic control filters, ematches, qevents, and hardware offload control structures.
- Important symbols: `struct tcf_walker`, `struct tcf_block_ext_info`, `struct tcf_qevent`, `struct tcf_exts`, ematch types (`tcf_ematch`, `tcf_ematch_ops`, `tcf_ematch_tree`), many offload structs (`tc_cls_u32_offload`, `tc_cls_matchall_offload`, `tc_cls_bpf_offload`, qdisc offload option structs), and a large set of inline helpers for binding, executing actions, validating flags, and matching input devices.
- Dependencies: qdisc core, action API, net namespace, optional `CONFIG_NET_CLS`, `CONFIG_NET_CLS_ACT`, `CONFIG_NET_EMATCH`, `CONFIG_NET_TC_SKB_EXT`.
- Integration role: this is the shared control plane between classifiers, actions, qdiscs, and device offload drivers.
- Risks/study notes: behavior changes sharply across configs due to stubbed helpers; block sharing and chain semantics matter for class binding; many offload structs are de facto driver ABI and must track UAPI semantics precisely.
