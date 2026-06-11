# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_bpf.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_bpf.h`
Purpose: traffic-control BPF action netlink ABI. Key items: `struct tc_act_bpf { tc_gen; }`, `TCA_ACT_BPF_*` attribute enum for parms/fd/name/tag/id, and dependency on `<linux/pkt_cls.h>`. Integration role: `tc` and netlink clients attach BPF actions via these attributes. Risks/study: ABI is attribute-driven and append-only; actual program semantics live outside this header.
