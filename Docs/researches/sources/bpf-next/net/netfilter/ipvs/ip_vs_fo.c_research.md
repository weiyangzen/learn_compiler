# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_fo.c

Source group: `group-004105-ee92248d646c`
Grouped report: `Docs/researches/groups/group-004105-ee92248d646c_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_fo.c`
Purpose: Very small weighted failover scheduler. It always chooses the highest-weight non-overloaded destination.

Important symbols/configuration:
- `ip_vs_fo_schedule()` scans `svc->destinations`, tracking the highest `weight`.
- It ignores overloaded destinations via `IP_VS_DEST_F_OVERLOAD`.
- Registration is through `ip_vs_fo_scheduler`, which only supplies `.schedule`.

Dependencies and integration:
- Uses generic scheduler registration from IPVS core.
- Reads destination flags, weights, and connection counters maintained elsewhere; it does not keep private state.

Risks:
- No load spreading: all eligible traffic goes to the single highest-weight destination until it is overloaded or its weight changes.
- Availability filtering is weaker than some other schedulers: it keys on overload and positive weight, not explicit richer placement logic.

Study notes:
- This is a policy module, not infrastructure. Nearly all behavior is visible in one loop.
- Compare it with `ip_vs_dh.c` to distinguish stateful schedulers from stateless “pick best current target” policies.
