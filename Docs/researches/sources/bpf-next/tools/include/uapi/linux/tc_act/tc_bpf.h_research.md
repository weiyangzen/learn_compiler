# Research: sources/bpf-next/tools/include/uapi/linux/tc_act/tc_bpf.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/tc_act/tc_bpf.h`
- Purpose: tc action-specific UAPI for BPF actions.
- Important symbols: `struct tc_act_bpf` using `tc_gen`; action attribute enum `TCA_ACT_BPF_*` for timing, parms, ops blob, FD, name, tag, ID.
- Dependencies: `<linux/pkt_cls.h>`.
- Integration role: used when attaching BPF-based tc actions through rtnetlink action messages.
- Risks: shares conventions with classifier BPF attributes but is a distinct ABI namespace; userspace must not confuse action and classifier enums.
- Study notes: intentionally thin wrapper because most common fields come from generic tc action infrastructure.
