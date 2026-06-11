# Research: sources/bpf-next/arch/s390/appldata/appldata_net_sum.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/appldata/appldata_net_sum.c`
- Purpose: appldata producer for aggregate network statistics across all interfaces in `init_net`.
- Important symbols: packed `struct appldata_net_sum_data`; `appldata_get_net_sum_data()` iterates `for_each_netdev_rcu`, sums `rtnl_link_stats64`, and records interface count plus timestamp; `ops` uses `APPLDATA_RECORD_NET_SUM_ID`.
- Dependencies: netdevice core, RCU, `dev_get_stats()`, and appldata base APIs.
- Integration/risk/study notes: aggregation is namespace-specific (`init_net` only) and externally ABI-visible via the packed record.
