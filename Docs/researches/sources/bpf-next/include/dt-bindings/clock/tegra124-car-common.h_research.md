# Research: sources/bpf-next/include/dt-bindings/clock/tegra124-car-common.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra124-car-common.h`
Purpose: common Tegra124/Tegra132 CAR binding. Important symbols: bit-aligned low IDs, extended IDs for aliases/shared bits, large PLL/derived/source namespace, audio muxes, and late additions like `PLL_M_UD`/`PLL_C_UD`. Dependencies/integration: included by SoC-specific CAR headers to preserve a shared ABI baseline. Risks/study: comments explicitly warn against blindly mapping IDs to `CLK_OUT_ENB` or reset bits; the common header already contains aliasing and SoC-family abstractions.
