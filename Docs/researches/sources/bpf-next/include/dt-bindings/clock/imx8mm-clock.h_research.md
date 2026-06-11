# Research: sources/bpf-next/include/dt-bindings/clock/imx8mm-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx8mm-clock.h`
i.MX8MM clock binding enumerates PLL references, PLL outputs, common fractional outputs (`SYS_PLL1_*`, `SYS_PLL2_*`), core sources/dividers, bus roots, and many IP-specific roots/gates through `IMX8MM_CLK_END`. This is a dense ABI for the 8M Mini CCM; study notes should separate global synthesized frequencies from root clocks and remember that later `*_CG` entries are gate views of already-defined PLL slices.
