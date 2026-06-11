# Research: sources/bpf-next/tools/include/uapi/linux/pkt_sched.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/pkt_sched.h`
- Purpose: traffic-control scheduler/qdisc/class UAPI covering queue statistics, handles, rate specs, and per-qdisc configuration/xstats structs.
- Important symbols: handle helpers `TC_H_*`, `struct tc_stats`, `tc_ratespec`, `tc_sizespec`, many `TCA_*` enums and per-qdisc structs for FIFO, TBF, SFQ, RED/GRED/CHOKE, HTB, HFSC, NETEM, MQPRIO, SFB, CODEL/FQ_CODEL/FQ, HHF, PIE, CBS, ETF, CAKE, TAPRIO.
- Dependencies: `<linux/types.h>` only; designed to be embedded in rtnetlink attributes.
- Integration role: netlink ABI for qdisc/class management, queue discipline stats collection, and hardware-offload policy negotiation from userspace.
- Risks: many fixed-point or units-sensitive fields (`usec`, `nsec`, bytes, packets, rates) are easy to misuse; enum ordering is ABI; typoed macros like `__TC_MQPRIO_MODE_MAX`/`SHAPER_MAX` reflect historical interface shape.
- Study notes: read alongside `pkt_cls.h` and `rtnetlink.h`; several newer schedulers expose nested stats trees rather than single flat structs.
