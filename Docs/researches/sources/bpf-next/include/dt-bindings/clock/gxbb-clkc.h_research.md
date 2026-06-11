# Research: sources/bpf-next/include/dt-bindings/clock/gxbb-clkc.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/gxbb-clkc.h`
Main GXBB clock-tree ID map with a large flat namespace covering PLLs, fixed-factor clocks, muxes/dividers, peripheral gates, video clocks, and AO-visible clocks, ending at `CLKID_ACODEC` 206. Integration is via Meson clock drivers and DT consumers that pass these numeric IDs; ABI stability matters because ranges are dense but not perfectly ordered, and there are mixed functional groups plus embedded subchains like VCLK/VCLK2 and SD/eMMC clock trees that are best studied by subsystem.
