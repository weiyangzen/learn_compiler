# Research: sources/bpf-next/drivers/mmc/core/mmc_ops.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/mmc_ops.c`
- Purpose: low-level MMC command helpers for status polling, idle/op-cond negotiation, CSD/CID/EXT_CSD transfers, busy handling, CMD6 switching, tuning, bus testing, BKOPS, sanitize, HPI, and CMDQ mode switching.
- Important symbols/configuration: `mmc_send_op_cond()` and `__mmc_send_op_cond_cb()` implement CMD1 polling; `__mmc_switch()` is the core EXT_CSD write path; `mmc_prepare_busy_cmd()`, `__mmc_poll_for_busy()`, `mmc_switch_status()` abstract busy completion; `tuning_blk_pattern_4bit/8bit` drive HS200 tuning validation; `mmc_run_bkops()`, `mmc_sanitize()`, `mmc_cmdq_enable()/disable()` expose higher-level maintenance features.
- Dependencies: uses `mmc_wait_for_cmd()`, `mmc_wait_for_req()`, `mmc_retune_hold/release()`, host `card_busy()` capability, host SPI/native mode differences, and card feature flags filled by `mmc.c`.
- Integration role: command/transport layer used by `mmc.c`, block paths, and test code. It centralizes card-state polling and timeout semantics so higher layers do not reimplement command details.
- Risks: SPI vs native response handling diverges in many paths; `__mmc_switch()` timing transitions are subtle and can temporarily change host timing before status verification; polling fallback behavior depends on host busy-detect support; temporary buffers are allocated for EXT_CSD/tuning/CXD reads.
- Study notes: `__mmc_switch()` and `mmc_send_op_cond()` are the two core control paths; `mmc_busy_cb()` explains how different “busy command” classes are interpreted.
