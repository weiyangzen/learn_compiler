# Research: sources/bpf-next/include/net/codel_impl.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/codel_impl.h`
Purpose: generic CoDel algorithm implementation shared by qdiscs. Important symbols: `codel_params_init()`, `codel_vars_init()`, `codel_Newton_step()`, `codel_control_law()`, `codel_should_drop()`, and `codel_dequeue()`. Dependencies/integration: consumes the callback types from `codel.h` and `INET_ECN_set_ce()` from `inet_ecn.h`; callers provide queue-specific dequeue, drop, length, and timestamp functions. Risks/study notes: this file only manages CoDel state, not external locking or backlog consistency; ECN and drop behavior diverge in several branches; the Newton-step inverse-sqrt approximation depends on correct `count` evolution and is intentionally approximate.
