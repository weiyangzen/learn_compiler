# Research: sources/bpf-next/net/sched/sch_blackhole.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_blackhole.c`
- Purpose: minimal qdisc that drops every packet immediately.
- Important symbols: `blackhole_enqueue()` calls `qdisc_drop()` and returns `NET_XMIT_SUCCESS | __NET_XMIT_BYPASS`; `blackhole_dequeue()`/`peek` always return `NULL`; `blackhole_qdisc_ops` exposes id `"blackhole"`.
- Dependencies: only basic qdisc API from `pkt_sched.h`; no private state, no class ops, no config parsing, no stats dumping beyond generic qdisc accounting.
- Integration role: simple plugin registered by `blackhole_init()` via `device_initcall`; usable anywhere `sch_api.c` can instantiate a qdisc by kind.
- Risks: essentially none in local logic, but return code semantics matter because callers may treat it as successful bypass rather than congestion/drop.
- Study notes: useful as a baseline example of the smallest possible `Qdisc_ops` implementation.
