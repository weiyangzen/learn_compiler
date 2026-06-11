# Research: sources/bpf-next/include/dt-bindings/clock/imx21-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx21-clock.h`
i.MX21 clock IDs cover sources, gates, muxes, dividers, peripheral roots, and many IPG/HCLK gates, ending at `IMX21_CLK_MAX`. Integration is standard for Freescale/NXP CCM drivers, but study notes should separate “topology” clocks from per-device gate clocks to avoid losing structure in the long flat list.
