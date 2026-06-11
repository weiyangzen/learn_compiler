# Research: sources/bpf-next/drivers/mmc/core/mmc_test.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/mmc_test.c`
- Purpose: debug/test driver for functional, stress, scatter-gather, timing, reset, and performance validation of MMC/SD cards via debugfs.
- Important symbols/configuration: debugfs files `test` and `testlist`; `mmc_test_cases[]` is the test catalog; `mmc_test_run()` drives prepare/run/cleanup; `mmc_test_area_*()` manages large-transfer test regions; `mmc_test_nonblock_transfer()` exercises async pre_req/post_req flows; `mmc_test_ongoing_transfer()` probes “commands during transfer”; `RESULT_*` encodes outcome classes.
- Dependencies: uses core/block helpers such as `mmc_set_blocklen`, `mmc_wait_for_req`, `mmc_erase`, `mmc_hw_reset`, `mmc_cmdq_disable/enable`, host caps/limits, debugfs, seq_file, and optional `CONFIG_HIGHMEM`.
- Integration role: standalone validation client of the MMC core, useful for host-driver bring-up and regression testing. It temporarily claims cards for testing and records per-card results in global lists.
- Risks: tests overwrite/erase card regions and are destructive within chosen areas; many tests depend on host limit fields being correct; async request testing assumes coherent `pre_req`/`post_req` support; long performance loops can run for tens of seconds; global result/debugfs lists are shared across cards and protected by a single mutex.
- Study notes: start at `mmc_test_cases[]`, then `mtf_test_write()` and `mmc_test_run()`; for performance logic, follow `mmc_test_area_init()` and `mmc_test_area_io_seq()`.
