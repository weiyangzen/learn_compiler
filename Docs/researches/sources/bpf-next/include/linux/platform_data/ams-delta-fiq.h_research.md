# Research: sources/bpf-next/include/linux/platform_data/ams-delta-fiq.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/ams-delta-fiq.h`
Defines fixed offsets into a shared FIQ buffer used by AMS Delta platform code and interrupt-driven device handlers. The macros describe metadata slots (`FIQ_MASK`, `FIQ_HEAD_OFFSET`, `FIQ_IRQ_PEND`, etc.) and the circular buffer start. This is an ABI-like shared-memory contract; the main risk is that every producer/consumer must agree on exact offsets and semantics because there is no struct or versioning.
