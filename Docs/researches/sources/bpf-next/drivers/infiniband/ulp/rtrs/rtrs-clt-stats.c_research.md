# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-stats.c

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-stats.c`
- Purpose: per-client-path statistics accounting and sysfs stringification/reset helpers for RTRS client.
- Important symbols/configuration: `rtrs_clt_update_wc_stats()`, `rtrs_clt_update_all_stats()`, `rtrs_clt_inc_failover_cnt()`, `rtrs_clt_stats_rdma_to_str()`, `rtrs_clt_reset_*()`, `rtrs_clt_init_stats()`.
- Dependencies: relies on `struct rtrs_clt_stats` / `rtrs_clt_stats_pcpu` from `rtrs-clt.h`, per-CPU APIs, `sysfs_emit*`, and request metadata (`usr_len`, `data_len`, `mp_policy`).
- Integration role: feeds sysfs-visible counters for RDMA bytes/op counts, CPU migration behavior, reconnect counts, and inflight request tracking. `MP_POLICY_MIN_INFLIGHT` requests increment a global inflight atomic.
- Risks and study notes: `rtrs_clt_update_wc_stats()` mixes `raw_smp_processor_id()`, `get_cpu_ptr()`, and per-CPU stats updates; it is optimized for fast-path accounting but worth reviewing for exact preemption assumptions. Reset helpers zero stats only when `enable` is true and otherwise return `-EINVAL`, matching expected sysfs “echo 1” semantics.
