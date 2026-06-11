# Research: sources/bpf-next/tools/testing/selftests/drivers/net/stats.py

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/stats.py`
Purpose: covers standard netdevice stats, qstats, pause/FEC stats exposure, procfs concurrency, and behavior across interface down/up and queue-count churn. Important symbols: `check_pause()`, `check_fec()`, `check_fec_hist()` validate optional ethtool stats; `pkt_byte_sum()` compares qstats against rtnetlink stats monotonically; `qstat_by_ifindex()` exercises targeted and per-queue dumps plus error paths; `procfs_hammer()` and `procfs_downup_hammer()` stress concurrent `/proc/net/dev` readers. Dependencies: `EthtoolFamily`, `NetdevFamily`, `RtnlFamily`, shell helpers, and disruptive test annotation. Integration role: regression coverage for stats consistency and race safety across multiple kernel interfaces. Risks/study notes: monotonicity-based assertions tolerate in-flight traffic but can still be timing-sensitive; several negative tests hard-code extack expectations.
