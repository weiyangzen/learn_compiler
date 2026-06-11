# Research: sources/bpf-next/include/net/tc_act/tc_ife.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_ife.h`
Purpose: tc IFE action metadata, including pluggable metadata field encoders/decoders. Important symbols: `tcf_ife_params`, `tcf_meta_info`, `tcf_meta_ops`, `register_ife_op()/unregister_ife_op()`, and helpers for u16/u32 meta allocation/validation/encoding. Dependencies/integration: tied to tc action core, Ethernet header rewriting, rtnetlink, and dynamically registered metadata operator modules. Risks/study notes: this is an extension-point header; module ownership, meta type validation, and list-managed `metalist` lifetime are the main things to audit.
