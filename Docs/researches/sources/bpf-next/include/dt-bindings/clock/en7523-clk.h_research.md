# Research: sources/bpf-next/include/dt-bindings/clock/en7523-clk.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/en7523-clk.h`
Purpose: Airoha EN7523/EN7581 clock ID definitions. Important symbols: EN7523 clocks (`GSW`, `EMI`, `BUS`, `SLIC`, `SPI`, `NPU`, `CRYPTO`, `PCIE`) plus `EN7581_CLK_EMMC`. Dependencies/integration: shared header across related SoCs, likely with the provider deciding which IDs exist. Risks/study notes: mixed-SoC file means not every ID applies to every compatible.
