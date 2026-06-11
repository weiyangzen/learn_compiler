# Research: sources/bpf-next/include/dt-bindings/clock/ingenic,jz4770-cgu.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4770-cgu.h`
JZ4770 further expands the CGU with multiple H/C bus clocks, multiple MMC muxes, PCM muxes, more I2C, AUX, and B/DMA-like units. The structure is still topological, so the best reading order is source/pll, bus, mux, peripheral, then always-on/RTC tails.
