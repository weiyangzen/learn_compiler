# Research: sources/bpf-next/include/linux/dim.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dim.h`
Purpose: public API for DIM, the adaptive interrupt moderation logic used by networking and RDMA paths. It exposes tuning state, moderation profiles, statistics/sampling structures, and entry points.

Important symbols: moderation/profile constants, `IS_SIGNIFICANT_DIFF`, `BIT_GAP`, `struct dim_cq_moder`, `struct dim_irq_moder`, `struct dim_sample`, `struct dim_stats`, `struct dim`, the several DIM state enums, and APIs such as `net_dim_init_irq_moder()`, `net_dim_setting()`, `dim_calc_stats()`, `net_dim()`, and `rdma_dim()`. Dependencies include `ktime`, workqueues, RCU, and `struct net_device`.

Integration role: device drivers collect samples, feed them into DIM, and apply returned RX/TX moderation profiles from worker context. Risks are mostly semantic: the algorithm relies on correct event/sample accounting, the work item must be cancelled explicitly with `net_dim_work_cancel()`, and profile arrays/modes must match the consumer’s hardware capabilities.

Study notes: `dim_update_sample()` and `dim_update_sample_with_comps()` show the expected sampling contract; the header carries most of the state-machine vocabulary needed to read implementations.
