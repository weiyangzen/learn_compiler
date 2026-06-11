# Research: sources/bpf-next/lib/dim/rdma_dim.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dim/rdma_dim.c`
- Purpose: RDMA-specific DIM tuning policy.
- Important symbols: `rdma_dim_step`, `rdma_dim_stats_compare`, `rdma_dim_decision`, public `rdma_dim`.
- Dependencies/configuration: depends on `<linux/dim.h>` and shared DIM state/sample helpers.
- Integration role: updates a synthetic measuring sample from completion counts, computes stats when enough events accumulated, and moves the profile index based on completions/sec and completion/event ratio rather than packet/byte throughput.
- Risks/study notes: unlike net DIM, this code never uses parking/tired transitions aggressively in the visible logic; it can snap to profile 0 when stats are “same” but `cpe_ratio` is low relative to the current index.
