# Research: sources/bpf-next/drivers/mmc/core/core.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/core.c`
- Purpose: central MMC core implementation for request execution, CQE flow, host claiming/runtime PM, voltage/power/timing control, card detection/rescan, erase/trim logic, and reset helpers.
- Important symbols: request path `mmc_start_request()`, `mmc_wait_for_req()`, `mmc_request_done()`, CQE helpers `mmc_cqe_start_req()`/`mmc_cqe_recovery()`, power/voltage helpers `mmc_power_up()`/`mmc_set_uhs_voltage()`, detection path `mmc_rescan()`, and erase path `mmc_erase()`.
- Dependencies/config: pulls in host ops, bus ops, SD/SDIO/MMC op helpers, slot GPIO, pwrseq, runtime PM, tracepoints, and optional `CONFIG_FAIL_MMC_REQUEST` fault injection.
- Integration role: this is the subsystem backbone that host drivers and card/block drivers both rely on. It mediates hardware ops, command preparation, retuning, and attach/detach behavior.
- Risks/study notes: very stateful code around `host->claimed`, retune hold/release, CQE on/off, and card removal races. Useful reading order: `mmc_start_request()` -> `mmc_wait_for_req_done()` -> `mmc_request_done()`, then `mmc_rescan()` and `mmc_erase()`.
