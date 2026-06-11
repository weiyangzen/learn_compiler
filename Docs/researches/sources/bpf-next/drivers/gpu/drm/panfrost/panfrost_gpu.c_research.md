# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gpu.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gpu.c`
- Purpose: Low-level GPU block control: IRQ handling, soft/hard reset, model/feature identification, quirk programming, power on/off, and cycle/timestamp counters.
- Important symbols/config: `panfrost_gpu_soft_reset()` is foundational; `gpu_models[]` maps probed IDs/revisions to feature and issue bitmasks; `panfrost_gpu_init_features()` reads all hardware capability registers and selects coherency mode; `panfrost_gpu_power_on()` powers L2/shaders/tiler using ready polls.
- Dependencies/integration/risks/study: depends on register definitions, issue/feature tables, perfcnt hooks, PM runtime, and SoC vendor quirk callbacks; key risk is hardware-model matching accuracy, since wrong feature/issue bits affect MMU/job correctness.
