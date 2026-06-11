# Research: sources/bpf-next/include/dt-bindings/clock/ingenic,jz4760-cgu.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4760-cgu.h`
JZ4760 adds dual PLLs, more bus layers (`HCLK/SCLK/H2CLK`), multiple MMC outputs, audio-serial muxes, GPS/GPU/VPU, low-power clocking, and DMA variants. The header is still a single flat ABI, but study notes should track mux-origin clocks like `MMC_MUX` and `SSI_MUX` separately from the terminal peripheral clocks.
