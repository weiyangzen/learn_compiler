# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/common.h

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/common.h`
Purpose: tiny shared header exporting the helpers from `common.c`. Important symbols: `fimc_find_remote_sensor()` and `__fimc_vidioc_querycap()`. Dependencies: generic device/V4L2/media headers only. Integration role: common include for local driver files that need graph or querycap helpers. Risks/study notes: no include guard is shown, so safety depends on translation-unit inclusion patterns or external guards.
