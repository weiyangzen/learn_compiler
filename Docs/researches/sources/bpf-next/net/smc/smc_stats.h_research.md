# Research: sources/bpf-next/net/smc/smc_stats.h

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_stats.h`
- Purpose: defines SMC statistics structures and the macro layer used by hot paths to update percpu counters cheaply.
- Important symbols/configuration: bucket enums `SMC_BUF_*`, structs `smc_stats[_tech|_rmbcnt|_memsize|_rsn]`, and macros such as `SMC_STAT_TX_PAYLOAD`, `SMC_STAT_RX_PAYLOAD`, `SMC_STAT_RMB_SIZE`, `SMC_STAT_INC`, `SMC_STAT_CLNT_SUCC_INC`, and `SMC_STAT_SERV_SUCC_INC`. Buffer-size bucketing is derived from `fls/fls64` over 8K-based shifts.
- Integration/risk/study notes: most macros infer transport type from `!smc->conn.lnk` (SMC-D vs SMC-R), so that invariant is shared across the subsystem. These are write-side only helpers; they assume `net->smc.smc_stats` has already been allocated and are unsafe before per-net init or after teardown.
