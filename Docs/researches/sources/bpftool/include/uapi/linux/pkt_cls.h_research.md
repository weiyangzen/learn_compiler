# Research: sources/bpftool/include/uapi/linux/pkt_cls.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/pkt_cls.h`
- Purpose: traffic-control classifier/action UAPI, including tc action opcodes, policing, u32/flower/BPF classifier attributes, and ematch metadata.
- Important symbols: `TC_ACT_*`, extended action encoding macros, `struct tc_police`, `TCA_*` action/classifier enums, `TCA_BPF_*`, `TCA_FLOWER_*`, `TCF_EM_*`, `struct tc_u32_sel`, `struct tcf_ematch_hdr`.
- Dependencies: includes `<linux/types.h>` and `<linux/pkt_sched.h>`; depends on qdisc/ratespec definitions from the latter.
- Integration role: paired with `tc_act/tc_bpf.h` for tc-BPF attachment/inspection and with rtnetlink attribute transport via other UAPI headers.
- Risks: classifier attribute namespaces are large and sparse; wrong enum values break interoperability. The extended action opcode/value packing is easy to mis-handle if treated as plain enums.
- Study notes: bpftool-specific relevance is strongest around `TCA_BPF_*` and action codes used when tc hooks run BPF programs.
