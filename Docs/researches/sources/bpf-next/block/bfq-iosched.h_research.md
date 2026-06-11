# Research: sources/bpf-next/block/bfq-iosched.h

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/bfq-iosched.h`
- Purpose: central BFQ scheduler header defining the persistent state for queues, entities, groups, per-device scheduling, cgroup stats, state flags, and the internal/public function boundaries between BFQ components.
- Important symbols/configuration: fixed scheduler constants such as `BFQ_IOPRIO_CLASSES`, `BFQ_MIN_WEIGHT..BFQ_MAX_WEIGHT`, `BFQ_WEIGHT_CONVERSION_COEFF`, `BFQ_SOFTRT_WEIGHT_FACTOR`, `BFQ_MAX_ACTUATORS`, and `BFQ_CL_IDLE_TIMEOUT`; compile-time behavior changes heavily under `CONFIG_BFQ_GROUP_IOSCHED` and `CONFIG_BFQ_CGROUP_DEBUG`.
- Core data model: `bfq_entity` is the generic schedulable node; it becomes a leaf `bfq_queue` when `my_sched_data == NULL`, or a hierarchical `bfq_group` node otherwise. `bfq_service_tree` and `bfq_sched_data` encode the multi-class B-WF2Q+ scheduling state. `bfq_data` is the per-device root with dispatch/accounting/idling/injection knobs.
- Dependencies: Linux block-layer types (`request_queue`, `request`, `bio`, `io_cq`, `blk_independent_access_range`, timers, rbtrees, hlist/list, tracing) and legacy blkcg rwstat helpers from `blk-cgroup-rwstat.h`.
- Integration role: this file is the ABI between BFQ source files. The prototypes expose queue lifecycle, cgroup migration/stat updates, entity activation/deactivation, next-queue selection, weight-tree management, and trace helpers used by implementation files such as `bfq-wf2q.c`.
- Risks: many invariants are purely structural and lock-based rather than type-enforced. Queue/group duality depends on `my_sched_data`, priority updates are lazy via `prio_changed`, and several counters/lists must stay in sync with service-tree membership and request-dispatch state. Multi-actuator arrays are statically bounded by `BFQ_MAX_ACTUATORS`, so logic depends on correct `actuator_idx` discipline.
- Study notes: follow `bfq_entity`, `bfq_queue`, and `bfq_data` first; then map the public prototypes to the lifecycle transitions described in comments. The comments around `next_in_service`, pending-req accounting, and burst/waker heuristics are the key to understanding later `.c` behavior.
