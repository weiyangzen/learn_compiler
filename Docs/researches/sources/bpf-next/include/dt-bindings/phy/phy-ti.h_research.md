# Research: sources/bpf-next/include/dt-bindings/phy/phy-ti.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy-ti.h`
Purpose: clock index constants for TI WIZ/SERDES bindings. Important symbols: mux clocks `TI_WIZ_PLL0_REFCLK`, `...PLL1_REFCLK`, `...REFCLK_DIG`, plus `TI_WIZ_PHY_EN_REFCLK` in a separate “misc” range. Dependencies/integration: used by TI SERDES/WIZ clock providers and their DT consumers. Risks/study notes: the sparse numbering reserves room for future expansion; code should not assume a dense contiguous list.
