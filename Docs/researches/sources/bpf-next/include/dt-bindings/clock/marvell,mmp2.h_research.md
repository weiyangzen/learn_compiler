# Research: sources/bpf-next/include/dt-bindings/clock/marvell,mmp2.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/marvell,mmp2.h`
MMP2/MMP3 binding mixes fixed clocks/PLLs, APB peripherals, and AXI peripherals in one long namespace, including a few MMP3 aliases to reused MMP2 values. The header is straightforward but historically layered; study by section headers and watch for cross-SoC aliases like `MMP3_CLK_GPU_BUS`.
