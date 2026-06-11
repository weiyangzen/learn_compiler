# Research: sources/bpf-next/include/dt-bindings/clock/exynos7885.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/exynos7885.h`
Purpose: Exynos7885 clock-controller ABI grouped by `CMU_TOP`, `CMU_CORE`, `CMU_PERI`, and `CMU_FSYS`. Important symbols: top shared PLL outputs and their routed bus/peripheral clocks, then per-domain user muxes and gate endpoints. Dependencies/integration: used by Exynos7885 clock-controller nodes; top-level IDs differ from per-domain IDs. Risks/study notes: local numbering per CMU and heavy use of `USER` mux IDs mean the correct provider and layer matter.
