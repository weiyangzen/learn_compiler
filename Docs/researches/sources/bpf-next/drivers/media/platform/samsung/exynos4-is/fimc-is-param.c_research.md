# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-param.c

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-param.c`
Purpose: host-side construction and copying of FIMC-IS firmware parameter blocks. Important symbols: `__fimc_is_hw_update_param()` copies one logical parameter block into shared memory; `__is_hw_update_params()` walks pending bitmaps and flushes changed blocks; the many `__is_set_*` helpers update specific ISP/DRC/FD controls while setting parameter bits; `fimc_is_set_initial_params()` builds full default configs for all major sub-blocks. Dependencies: protocol/types from `fimc-is.h`, `fimc-is-command.h`, `fimc-is-errno.h`, `fimc-is-param.h`, and sensor metadata. Integration role: converts Linux-side control/format state into the shared `is_region` memory consumed by firmware before `HIC_SET_PARAMETER`. Risks/study notes: pending bits are split across `p_region_index[0]` and `[1]`, with FD offsets adjusted manually by `-32`; repeated command aggregation for adjust/FD config is easy to get wrong; default values hardcode preview/capture geometry and many firmware-specific constants.
