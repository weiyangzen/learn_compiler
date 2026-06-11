# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite.h

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite.h`
- Purpose: FIMC-LITE shared types, state bits, queue helpers, and public constants.
- Important symbols: `struct flite_drvdata`, `struct flite_frame`, `struct flite_buffer`, `struct fimc_lite`, state enum (`ST_FLITE_*`), queue helper inlines, `fimc_lite_active()`.
- Dependencies/config: shared across `fimc-lite.c` and register code; relies on V4L2/media/vb2 and `exynos-fimc.h`.
- Integration role: defines driver-private state layout used by platform, subdevice, and video-node paths.
- Risks: `fimc_lite_active()` acquires `slock`, so callers must avoid nesting with the same lock held; queue-pop helpers assume non-empty lists.
- Study notes: `out_path` is atomic because media-link setup changes routing outside normal stream state; `reqbufs_count` and `buf_index` drive DMA start-address slot rotation.
