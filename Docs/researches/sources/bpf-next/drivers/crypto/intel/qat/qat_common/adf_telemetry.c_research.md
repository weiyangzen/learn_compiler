# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_telemetry.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_telemetry.c`
Purpose/role: core telemetry engine that allocates DMA/history buffers, starts/stops firmware telemetry, snapshots samples into a history ring, and validates firmware-reported slice counts. Important symbols: `adf_tl_alloc_mem/free_mem()`, `tl_work_handler()`, `adf_tl_run()`, `adf_tl_halt()`, `adf_tl_init/start/stop/shutdown()`, and `adf_set_cmdq_cnt()`.
Dependencies/integration: depends on generic TL hardware metadata (`GET_TL_DATA`), admin TL commands, the shared misc workqueue, coherent DMA, and later debugfs readers. Risks/study notes: the worker uses message-count change detection and can snapshot twice if the DMA buffer changed mid-copy; unsupported-firmware handling in `adf_tl_start()` frees the telemetry allocation and returns `-EOPNOTSUPP`, so later callers must tolerate a NULL subsystem.
