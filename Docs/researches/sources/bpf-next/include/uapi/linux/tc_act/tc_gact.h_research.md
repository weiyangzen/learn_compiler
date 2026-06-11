# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_gact.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_gact.h`
Purpose: generic tc action ABI, including probabilistic behavior. Important symbols: `struct tc_gact`, `struct tc_gact_p` with probability type/value/action, `PGACT_*`, and `TCA_GACT_*` attrs; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: netlink schema for drop/continue/etc. actions with optional probabilistic execution. Risks/study: `paction` meaning comes from generic tc action space, and probabilistic modes are limited to defined enum values.
