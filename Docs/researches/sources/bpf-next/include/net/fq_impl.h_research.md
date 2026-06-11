# Research: sources/bpf-next/include/net/fq_impl.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/fq_impl.h`
- Purpose: inline implementation of the generic fair-queuing engine declared in `fq.h`.
- Important symbols: enqueue/dequeue/drop/reset helpers (`fq_tin_enqueue()`, `fq_tin_dequeue()`, `fq_flow_drop()`, `fq_reset()`), classifier/hash selection (`fq_flow_idx()`, `fq_flow_classify()`), and “fattest flow” eviction.
- Dependencies/integration: assumes caller holds `fq->lock` for most operations; allocates flow table via `kvzalloc_objs()` and bitmap helpers.
- Risks/study notes: starvation avoidance and DRR behavior are encoded in list moves between `new_flows` and `old_flows`; memory overlimit handling drops from the fattest flow, not necessarily the newest offender, which affects QoS behavior.
