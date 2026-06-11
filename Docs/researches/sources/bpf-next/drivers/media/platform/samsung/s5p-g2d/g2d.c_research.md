# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d.c`
- Purpose: full V4L2 mem2mem driver for the Samsung 2D accelerator, including formats, queues, controls, crop/compose, job submission, ISR, probe/remove, and OF-based variant selection.
- Important symbols: `formats[]`, `g2d_qops`, `queue_init`, `g2d_setup_ctrls`, `device_run`, `g2d_isr`, `g2d_probe/remove`, `g2d_ioctl_ops`, `exynos_g2d_match`.
- Dependencies/integration: sits on vb2 DMA-contig and v4l2-m2m; uses `g2d-hw.c` for MMIO; clocks are prepared at probe and gate-enabled per job.
- Risks/study notes: selection validation only rejects negative offsets, not zero/oversized rectangles, so hardware programming later may see invalid geometry. `vidioc_g_selection()` appears to swap stored offsets (`left = o_height`, `top = o_width`), which is worth auditing. Driver state is single-current-context (`dev->curr`) and completion assumes exactly one queued src/dst buffer per job.
