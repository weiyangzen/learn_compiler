# Research: sources/bpf-next/drivers/mmc/host/sunplus-mmc.c

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/sunplus-mmc.c`
- Purpose: platform MMC/SD/SDIO host driver for `sunplus,sp7021-mmc`; wraps register-level command/data sequencing, DMA/PIO selection, bus timing, and runtime PM around Linux `mmc_host_ops`.
- Important symbols/config: `struct spmmc_host`, `struct spmmc_tuning_info`, large register/bitfield map, `SPMMC_MAX_DMA_MEMORY_SECTORS=8`, `SPMMC_MAX_BLK_COUNT=65536`, `spmmc_request()`, `spmmc_check_error()`, `spmmc_execute_tuning()`, threaded IRQ pair `spmmc_irq()`/`spmmc_func_finish_req()`.
- Dependencies/integration: uses MMC core (`mmc_of_parse`, `mmc_send_tuning`, `mmc_request_done`), DMA mapping APIs, clocks/resets/runtime PM, and DT matching via `spmmc_of_table`; probe sets host limits and adds the host directly.
- Risks/study notes: `spmmc_prepare_data()` can set `data->error` on DMA-map failure but `spmmc_request()` still triggers the command and later `spmmc_check_error()` may overwrite success state; tuning loop breaks on first passing sample so `candidate_dly` never accumulates a full window despite `spmmc_find_best_delay()` expecting one; reset path documents a hardware DMA-reset ordering bug that is central to controller reliability.
