# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc.c

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc.c`
- Purpose: main driver entrypoint and runtime coordinator: open/release, IRQ handling, watchdog recovery, DMA-memory setup, probe/remove, PM suspend/resume, and variant tables.
- Important symbols: context scheduling helpers (`set_work_bit*`, `s5p_mfc_get_new_ctx`), interrupt handlers (`s5p_mfc_handle_frame`, `s5p_mfc_handle_seq_done`, `s5p_mfc_handle_error`), `s5p_mfc_probe/remove`, and per-generation `s5p_mfc_variant` tables matched via `exynos_mfc_match`.
- Dependencies/integration: ties V4L2 nodes, vb2 queues, firmware/control code, PM, IRQs, and hardware ops/command tables together; runtime behavior is heavily delegated through `dev->mfc_ops` and `dev->mfc_cmds`.
- Risks/study notes: concurrency is central here: `irqlock`, `condlock`, `mfc_mutex`, `hw_lock`, timers, and workqueues all interact. The error/watchdog paths aggressively tear down queues and reload firmware, so state-machine tracing is essential when studying bugs.
