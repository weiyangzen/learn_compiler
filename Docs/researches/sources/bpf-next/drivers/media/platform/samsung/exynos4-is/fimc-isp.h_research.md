# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp.h

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp.h`
- Purpose: ISP-side data structures, constants, debug macro, and exported prototypes shared by ISP core and ISP video-node code.
- Important symbols: size/alignment limits (`FIMC_ISP_*`), pad indices, `struct fimc_isp_ctrls`, `struct isp_video_buf`, `struct fimc_is_video`, `struct fimc_isp`, `ctrl_to_fimc_isp()`.
- Dependencies/config: uses V4L2/media/vb2 types plus `exynos-fimc.h` format structures.
- Integration role: defines the in-memory contract between ISP subdevice control logic and DMA capture logic.
- Risks: `FIMC_ISP_MAX_BUFS` is 4 while request-buffer limits elsewhere allow up to 32; that mismatch matters because the `.c` file indexes `buffers[]` by request count.
- Study notes: two independent locks exist: `video_lock` for node ops and `subdev_lock` for pad/control ops; driver state bits here are only for DMA capture, not full ISP firmware state.
