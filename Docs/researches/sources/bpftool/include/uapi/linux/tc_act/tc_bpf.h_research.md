# Research: sources/bpftool/include/uapi/linux/tc_act/tc_bpf.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/tc_act/tc_bpf.h`
- Purpose: UAPI for the tc BPF action specifically.
- Important symbols: `struct tc_act_bpf { tc_gen; }`, `TCA_ACT_BPF_*` enum fields for timing, parameters, ops length/blob, FD, name, tag, and ID.
- Dependencies: includes `<linux/pkt_cls.h>` and thus inherits tc action/classifier definitions.
- Integration role: narrow schema for tc action instances backed by BPF programs; complements `TCA_BPF_*` classifier attrs from `pkt_cls.h`.
- Risks: tiny but ABI-critical. `tc_gen` macro expansion means field order comes from another header; consumers must match exact struct layout.
- Study notes: this file is mostly a namespace wrapper around tc BPF action metadata.
