# Research: sources/bpf-next/include/dt-bindings/clock/tegra20-car.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra20-car.h`
Purpose: binding constants for the Tegra20 CAR block, explicitly documenting that low IDs mirror `CLK_OUT_ENB` bits and that some register bits affect multiple logical clocks. Important symbols include the first 96 bit-like clocks, the overflow IDs for split semantics such as `UARTB`, `VFIR`, `SPDIF_IN/OUT`, `VI/VI_SENSOR`, and derived/root clocks like `OSC`, `PLL_*`, `SCLK`, `CCLK`, `HCLK`, `PCLK`, `CLK_MAX`. Dependencies/integration: board DTs and CAR drivers depend on these numeric values to map CAR register bits into Linux clock handles. Risks/study notes: comments warn that interpreting IDs as raw bit numbers is unsafe for multiplexed/shared bits; aliases like `clk_s` and audio naming variants are documented inline and should be preserved for compatibility reasoning.
