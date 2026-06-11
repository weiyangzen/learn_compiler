# Research: sources/bpf-next/include/dt-bindings/clock/tegra234-clock.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra234-clock.h`
Purpose: large, comment-rich DT binding ABI for Tegra234 clocks, covering classic peripheral clocks plus newer GPU GPC splits, NVHS/GBE/MGBE networking clocks, display pipeline internals, DLA/PVA, DSIPLL/SPPLL/VPLL, and monitored branches. Important symbols are the `TEGRA234_CLK_*` IDs with unsigned suffixes, including special logical/control clocks (`EMC`, `UPHY_PLL3`, `PLLNVHS_HPS`, `PLLE_HPS`, `GPUSYS`) and aliases for cluster/core vs DSU NAFLL names. Dependencies/integration: this file is the shared numeric contract between DT, BPMP/clock firmware-facing drivers, and Linux consumers. Risks/study notes: sparse numbering, many “logical” or “monitored” clocks, compatibility aliases (`NAFLL_CLUSTER0` vs `_CORE`) and TODO-tagged names mean consumers must distinguish rate-setting handles from physical leaf clocks; comments are part of the usable spec here.
