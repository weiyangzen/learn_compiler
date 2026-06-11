# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_gate.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_gate.h`
Purpose: tc gate action ABI for time-aware scheduling. Important symbols: `struct tc_gate`, nested entry-list attribute enums (`TCA_GATE_ENTRY_*`, `TCA_GATE_ONE_ENTRY_*`), and top-level attrs for base/cycle time, flags, priority, and clockid; depends on `<linux/pkt_cls.h>`. Integration role: netlink encoding for gate control lists used by time-sensitive networking features. Risks/study: nested attribute structure is the main complexity; timing units/clock source are carried out-of-band by attr meaning.
