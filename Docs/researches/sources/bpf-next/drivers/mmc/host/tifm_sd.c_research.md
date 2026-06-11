# Research: sources/bpf-next/drivers/mmc/host/tifm_sd.c

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/tifm_sd.c`
- Purpose: TI FlashMedia SD host driver layered on `tifm` socket events; supports DMA or PIO transfers, stop-command orchestration, and deferred completion via workqueue plus watchdog timer.
- Important symbols/config: module params `no_dma` and `fixed_timeout`; `struct tifm_sd` tracks request state, SG progress, bounce buffer, carry byte, and timer; key flow is `tifm_sd_request()` -> IRQ-driven `tifm_sd_card_event()` / `tifm_sd_data_event()` -> `tifm_sd_check_status()` -> `tifm_sd_end_cmd()`.
- Dependencies/integration: integrates with `struct tifm_dev` callbacks (`sock->card_event`, `sock->data_event`), `tifm_map_sg()`/`tifm_unmap_sg()`, MMC host ops, and system bottom-half workqueue `system_bh_wq`.
- Risks/study notes: fixed 1s request timeout is hardcoded and explicitly not driven by `cmd->busy_timeout`; `tifm_sd_op_flags()` only handles `MMC_RSP_NONE/R1/R1B/R2/R3` and `BUG()`s otherwise; odd-byte FIFO packing and `DATA_CARRY` handling are subtle and central to correctness when DMA cannot cover aligned full blocks.
