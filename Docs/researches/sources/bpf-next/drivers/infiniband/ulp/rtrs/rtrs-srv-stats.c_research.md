# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-stats.c

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-stats.c`
- Purpose: minimal server stats implementation for RDMA counters exposed via sysfs.
- Important symbols:
  `rtrs_srv_reset_rdma_stats()` zeroes per-CPU counters; `rtrs_srv_stats_rdma_to_str()` aggregates per-CPU read/write counts and bytes into one line.
- Dependencies:
  `struct rtrs_srv_stats` / `rtrs_srv_stats_rdma_stats` from `rtrs-srv.h`; `for_each_possible_cpu`, `sysfs_emit`.
- Integration role:
  backing logic for the `rdma` stats attribute defined in `rtrs-srv-sysfs.c`.
- Risks:
  aggregation is lockless and approximate by design; reset only accepts `"1"` via the generated sysfs store helper.
- Study notes:
  the stats surface is intentionally much smaller than the client-side stats API in this subset.
