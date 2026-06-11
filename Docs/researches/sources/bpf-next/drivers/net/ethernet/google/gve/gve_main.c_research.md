# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_main.c

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_main.c`
- Purpose: driver backbone for PCI probe/remove, admin/device-resource setup, queue memory lifecycle, NAPI/IRQ handling, resets, XDP/XSK registration, RSS cache init, and runtime feature toggles.
- Important symbols: probe/setup path (`gve_probe`, `gve_init_priv`, `gve_setup_device_resources`), queue lifecycle (`gve_open`, `gve_close`, `gve_queues_start`, `gve_queues_stop`, `gve_adjust_config`), reset path (`gve_reset`, `gve_reset_and_teardown`, `gve_reset_recovery`), NAPI pollers (`gve_napi_poll`, `gve_napi_poll_dqo`), XDP/XSK management (`gve_xdp`, `gve_set_xdp`, pool enable/disable).
- Dependencies: orchestrates nearly every other visible file plus adminq/register helpers; switches behavior heavily on queue format (`GQI` vs `DQO`, `QPL` vs raw addressing).
- Integration role: central owner of `struct gve_priv`, workqueue/service task, MSI-X notification blocks, stats report DMA buffer, per-queue registration, and netdev ops/stat ops/queue-mgmt ops.
- Risks: many error paths intentionally trigger reset instead of local cleanup, so recovery assumptions matter; queue reconfiguration closes old queues only after allocating new ones, which reduces downtime but raises temporary memory pressure; XDP, header-split, HW-GRO, RX buffer size, and queue counts have hard compatibility constraints enforced here.
- Study notes: single-RX-queue stop/start uses whole-device quiescence; DQO interrupt rescheduling is CPU-affinity aware; reset clears some counters (`interface_up/down`, `stats_report_trigger_cnt`) after incrementing `reset_cnt`, which matters when interpreting stats across resets.
