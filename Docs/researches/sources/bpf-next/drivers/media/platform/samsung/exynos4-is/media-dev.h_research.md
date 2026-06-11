# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/media-dev.h

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/media-dev.h`
- Purpose: shared media-device topology/types for the Exynos camera stack.
- Important symbols: node-name constants, `enum fimc_subdev_index`, `struct fimc_pipeline`, `struct fimc_sensor_info`, `struct fimc_md`, helpers `entity_to_fimc_mdev()`, `notifier_to_fimc_md()`, graph lock wrappers, `fimc_md_is_isp_available()`.
- Dependencies/config: ties together FIMC core, FIMC-LITE, CSIS, V4L2/media, and clock-provider structures.
- Integration role: provides the shared in-memory model for global media graph registration and pipeline traversal.
- Risks: `struct fimc_md` owns cross-driver pointers and graph iterators, so lifetime ordering between platform child devices and media-device teardown matters.
- Study notes: `sensor[].pdata` is the per-source transport description propagated into host drivers; `host` notification linkage is only described here and set up from `media-dev.c`.
