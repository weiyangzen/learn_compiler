# Research: sources/bpf-next/net/sched/sch_qfq.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_qfq.c`
- Purpose: implements `qfq`, a classful Quick Fair Queueing Plus scheduler using virtual time, grouped aggregates, and DRR inside aggregates.
- Important symbols/config: `struct qfq_sched`, `struct qfq_group`, `struct qfq_aggregate`, `struct qfq_class`; state bitmaps `ER/IR/EB/IB`; constants like `QFQ_MAX_INDEX`, `QFQ_MAX_SLOTS`, `QFQ_MAX_AGG_CLASSES`.
- Core flow: classes are grouped into aggregates by `(weight, lmax)`; enqueue activates classes inside aggregates, aggregates get timestamps `S/F` and are slotted into groups; dequeue serves the in-service aggregate, updates virtual time `V`, and reschedules aggregates when their budget is exhausted.
- Dependencies: class hash, tcf filter/block APIs, per-class child qdiscs, rate estimators, heavy use of lists, hlists, and fixed-point arithmetic.
- Integration role: qdisc id `"qfq"` provides classful fair sharing with per-class leaf qdiscs and explicit weight/lmax configuration via `TCA_QFQ_WEIGHT` and `TCA_QFQ_LMAX`.
- Risks: correctness depends on tight timestamp, slot, and bitmap invariants; aggregate changes can reparent active classes; total weight is bounded by `QFQ_MAX_WSUM`; dynamic `lmax` growth on enqueue can trigger aggregate migration.
- Study notes: start with aggregate lifecycle helpers (`qfq_find_agg`, `qfq_update_agg`, `qfq_activate_agg`, `qfq_deactivate_agg`) before diving into the eligibility math.
