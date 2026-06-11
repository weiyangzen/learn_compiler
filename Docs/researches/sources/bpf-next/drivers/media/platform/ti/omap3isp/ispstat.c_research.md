# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispstat.c

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispstat.c`
Purpose: generic statistics-buffer core for OMAP3 ISP statistic engines (H3A AF, H3A AEWB, histogram-like blocks), covering DMA/coherent buffer management, buffer integrity checking, ioctl-time config, enable/disable state, ISR processing, and event delivery.

Important symbols/configuration: `MAGIC_SIZE`/`MAGIC_NUM` guard bytes, `AF_EXTRA_DATA`, and `NUM_H3A_RECOVER_BUFS` implement hardware-workaround logic. `isp_stat_buf_check_magic()` and `isp_stat_buf_insert_magic()` detect underrun/overflow/corruption at buffer edges. `omap3isp_stat_config()` computes inflated allocation sizes for H3A recovery cases. `__stat_isr()` is the central state machine for buffer completion, reprogramming, disable sequencing, and event emission.

Dependencies: DMA API, V4L2 event framework, `ispstat_ops` callbacks, pipeline frame counter from `isp_pipeline`, and stat-level locking via `stat->isp->stat_lock` plus `ioctl_lock`.

Integration role: this is the reusable middle layer used by concrete stat engines. It hides buffer lifecycle, buffer corruption detection, and most enable/disable transitions behind an `ops` table, so per-engine code only validates config, sets registers, reports busy, and optionally performs post-IRQ buffer processing.

Risks: there are many hardware workarounds and state flags (`configured`, `update`, `buf_processing`, `sbl_ovl_recover`, `buf_err`, `state`), so reasoning about transitions is nontrivial. Buffer ownership crosses IRQ context, DMA completion, and userspace copyout; the `locked_buf`/`active_buf` exclusion rules are essential. Allocation sizing is intentionally larger than nominal and tightly coupled to undocumented hardware quirks.

Study notes: start with `struct ispstat_ops` in the header, then trace `omap3isp_stat_config()`, `omap3isp_stat_enable()`, `isp_stat_try_enable()`, and `__stat_isr()`. The H3A-specific hacks dominate the design.
