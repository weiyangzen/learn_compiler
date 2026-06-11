# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gk20a.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gk20a.c`
- Purpose: Tegra GK20A PMU implementation focused on software DVFS rather than uploaded PMU firmware.
- Important symbols/deps: `struct gk20a_pmu`, `gk20a_pmu_dvfs_*` helpers, `nvkm_alarm`; depends on `clk`, `volt`, `timer`, and falcon perf counters at slots `BUSY_SLOT`/`CLK_SLOT`.
- Integration/risk/study notes: periodic `gk20a_pmu_dvfs_work()` samples utilization, smooths load, and asks clock code to change `pstate`. Global static `gk20a_dvfs_data` is shared, `gk20a_pmu_new()` leaks allocated memory on `nvkm_pmu_ctor()` failure, and DVFS correctness depends on CLK/VOLT becoming ready after PMU init.
