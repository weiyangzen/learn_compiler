# Research: sources/bpf-next/net/rds/sysctl.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/sysctl.c`
- Purpose: registers global `net/rds` sysctls controlling reconnect timing, ACK pacing, and ping enablement.
- Important symbols/configuration: exported globals `rds_sysctl_reconnect_min_jiffies`, `rds_sysctl_reconnect_max_jiffies`, `rds_sysctl_max_unacked_packets`, `rds_sysctl_max_unacked_bytes`, `rds_sysctl_ping_enable`; table entries use `proc_doulongvec_ms_jiffies_minmax` and `proc_dointvec`.
- Dependencies: tied directly to reconnect logic in `threads.c` and ACK-request logic in `send.c`.
- Integration role: runtime tuning surface for all RDS transports.
- Risks: min/max fields cross-reference each other; incorrect units would affect backoff behavior globally.
- Study notes: initialization converts only the minimum from ms to jiffies explicitly; max defaults to `HZ`.
