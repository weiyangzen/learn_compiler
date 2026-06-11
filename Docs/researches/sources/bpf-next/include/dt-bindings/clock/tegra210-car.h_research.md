# Research: sources/bpf-next/include/dt-bindings/clock/tegra210-car.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra210-car.h`
Purpose: Tegra210 CAR binding IDs, following the same “first N IDs match enable bits” convention but extended to 224 base clocks plus higher derived/split clocks. Important symbols include shared-bit spillovers (`UARTB`, `VFIR`, `FUSE/FUSE_BURN`, `SPDIF` pair), many PLL outputs, XUSB source clocks, display/audio sync clocks, and `TEGRA210_CLK_CLK_MAX 394`. Dependencies/integration: clock driver tables and DT clock specifiers must match this map exactly. Risks/study notes: there are deliberate numeric aliases (`CLK_M_DIV2`/`OSC_DIV2`, `CLK_M_DIV4`/`OSC_DIV4`, `SOR0_LVDS` deprecated to `SOR0_OUT`), many reserved holes, and comments identifying multi-effect bits that should block naive register-bit assumptions.
