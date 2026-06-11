# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_device.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_device.c`
- Purpose: Core hardware bring-up/tear-down and PM orchestration for a `panfrost_device`.
- Important symbols/config: staged init helpers cover resets, clocks, regulators, multi-power-domain attachment, devfreq, MMIO mapping, GPU/MMU/JM/perfcnt, and GEM; `panfrost_exception_name()` maps UAPI exception codes; PM callbacks manage runtime/system suspend with feature bits `GPU_PM_RT`, `GPU_PM_CLK_DIS`, `GPU_PM_VREG_OFF`.
- Dependencies/integration/risks/study: this is the subsystem spine connecting all lower layers; integration relies on `pfdev->comp` SoC data from `panfrost_drv.c`; risks are complex unwind paths, AS/job reset interactions during PM, and feature-bit-driven divergence across SoCs.
