# Research: sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-v4l2.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-v4l2.c`
- Purpose: V4L2 mem2mem frontend for the BDISP blitter.
- Important symbols: `bdisp_formats[]` supported input/output formats, `bdisp_device_run()` job launcher, VB2 ops (`bdisp_qops`), format/crop ioctls, runtime PM hooks, and IRQ handlers (`bdisp_irq_handler`/`bdisp_irq_thread`).
- Dependencies: uses V4L2 M2M, VB2 DMA-contig, runtime PM, platform IRQ/clock APIs, and the hardware helpers from `bdisp-hw.c`.
- Integration role: owns user-facing `/dev/video*` behavior. It translates queue state and controls into `bdisp_ctx` fields, maps vb2 buffers to DMA addresses, starts hardware, and completes jobs on interrupt/timeout.
- Risks: stop/suspend/error paths are state-heavy (`BDISP_CTX_STOP_REQ`, `ST_M2M_RUNNING`, `ST_M2M_SUSPENDING`) and easy to race; `bdisp_get_addr()` derives plane addresses from contiguous layout assumptions instead of per-plane vb2 addresses; selection alignment uses `w_align` for height alignment in one path.
- Study notes: the execution path is `streamon` → `device_run` → `bdisp_get_bufs` → `bdisp_hw_reset`/`bdisp_hw_update` → IRQ thread → `bdisp_job_finish`. Review that before ioctl details.
