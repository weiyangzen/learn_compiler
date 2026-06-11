# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/base.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/base.c`
Generic `nvkm_clk` core: builds P-states/C-states from VBIOS perf/cstep/boost tables, validates them against voltage/temperature/boost policy, and drives asynchronous reclocking via `nvkm_pstate_work()`. Important symbols are `nvkm_clk_adjust()`, `nvkm_cstate_prog()`, `nvkm_pstate_prog()`, the `NvClkMode*`/`NvBoost` options, and `nvkm_clk_ctor()` wiring of domain tables and optional static pstates. It integrates BIOS, `volt`, `therm`, `fb->ram`, PCIe link control, and per-chip `func->read/calc/prog/tidy`; risk points are state being updated before hardware programming fully succeeds, many `-ENODEV` special cases, and heavy dependence on correct BIOS/domain metadata.
