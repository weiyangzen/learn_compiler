# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_clock.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_clock.c`
- Purpose: mlx4 Ethernet PTP/PHC support and CQE timestamp conversion.
- Important symbols/configuration: raw clock reader `mlx4_en_read_clock()`, CQE timestamp parser `mlx4_en_get_cqe_ts()`, timecounter conversion helpers, PHC ops (`mlx4_en_phc_adjfine/adjtime/gettime/settime`), overflow maintenance `mlx4_en_ptp_overflow_check()`, and initialization/removal in `mlx4_en_init_timestamp()` / `mlx4_en_remove_timestamp()`.
- Dependencies/integration: builds on Linux `cyclecounter`, `timecounter`, `ptp_clock`, and device-provided `mlx4_read_clock()`; consumed by Ethernet RX/TX timestamping logic.
- Risks/study notes: correctness depends on callers periodically invoking the overflow check; the CQE timestamp carry logic (`timestamp_hi + !lo`) is easy to miss during audit; one `mlx4_en_dev` shares the PHC across ports.
