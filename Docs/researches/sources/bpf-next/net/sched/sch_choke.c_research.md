# Research: sources/bpf-next/net/sched/sch_choke.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_choke.c`
- Purpose: CHOKe AQM, a RED-derived queue that randomly compares incoming packets against queued packets and penalizes matching aggressive flows without maintaining explicit per-flow state.
- Important symbols/config: `choke_sched_data` combines RED parameters/vars with a ring-table `tab[]` that can contain holes. `choke_enqueue()` updates RED average queue size, optionally compares against a random queued skb via `choke_match_random()`, and then applies RED mark/drop logic. `choke_change()` parses `TCA_CHOKE_PARMS`, `TCA_CHOKE_STAB`, `TCA_CHOKE_MAX_P`, resizes the table, and reinitializes RED.
- Dependencies: depends on RED helpers (`red_*`), flow dissector digests cached in `choke_skb_cb`, ECN marking, qdisc stats/backlog helpers, and kvmalloc-backed packet table management.
- Integration role: standalone qdisc with minimal/no class hierarchy, but supports classifier override semantics indirectly through packet flow-key extraction rather than `cl_ops`.
- Risks: random-queue sampling over a sparse table with holes is approximate; resizing can drop packets while compacting; flow match depends on dissector digest and protocol equality only; head/tail hole maintenance must stay consistent with `sch->q.qlen`.
- Study notes: understand the two independent control layers in enqueue: CHOKe flow-match drop first, then RED early/forced mark/drop decisions.
