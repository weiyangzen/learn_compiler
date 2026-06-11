# Research: sources/bpf-next/block/bfq-wf2q.c

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/bfq-wf2q.c`
- Purpose: implementation of BFQ’s hierarchical B-WF2Q+ scheduler mechanics: timestamp math, active/idle tree maintenance, eligibility lookup, activation/requeue/deactivation, and leaf queue selection.
- Important symbols/configuration: `WFQ_SERVICE_SHIFT` defines fixed-point precision for virtual-time arithmetic; `bfq_gt`, `bfq_delta`, `bfq_calc_finish`, and `bfq_calc_vtime_jump` are the basic time-domain helpers. `CONFIG_BFQ_GROUP_IOSCHED` changes parent-budget propagation, active-entity counting, and whether non-leaf entities can remain candidates for `next_in_service`.
- Key logic: active trees are ordered by `finish`, with `min_start` maintained for logarithmic lookup of the first eligible entity. `bfq_update_next_in_service` caches the next candidate and avoids full lookups in some activation paths. `bfq_get_next_queue` walks from root scheduler state down to a leaf queue, setting `in_service_entity` along the path and then repairing cached next candidates upward.
- Dependencies: entirely tied to the structures and helpers declared in `bfq-iosched.h`, plus kernel rbtrees/lists and time helpers like `jiffies_to_msecs`.
- Integration role: this file is BFQ’s scheduling core. Higher-level BFQ code can treat queue activation, expiration, service charging, and busy/idle transitions as operations on `bfq_queue`; this file translates them into hierarchical service-tree updates.
- Risks: correctness depends on delicate invariants between `entity->tree`, `on_st_or_in_serv`, `service`, `budget`, and `sched_data->{in_service_entity,next_in_service}`. The code explicitly admits a fairness compromise in `__bfq_entity_update_weight_prio` because weight changes may be applied “too early”. Expiration paths have special handling where `in_service_entity` remains non-NULL temporarily, so callers must pass the `expiration` flag correctly.
- Study notes: trace one queue through `bfq_add_bfqq_busy` -> `bfq_activate_bfqq` -> `bfq_get_next_queue` -> `bfq_bfqq_served` -> `bfq_del_bfqq_busy` / `bfq_requeue_bfqq`. The most important conceptual split is between “true activation” and “requeue/reposition”.
