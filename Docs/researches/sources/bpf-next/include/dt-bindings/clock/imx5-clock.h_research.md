# Research: sources/bpf-next/include/dt-bindings/clock/imx5-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx5-clock.h`
Large i.MX5 binding spanning fundamental buses, UART/ESDHC/ECSPI/USB clock roots, many peripheral gates, display/audio/video clocks, PLL switches, and output clocks up to `IMX5_CLK_END`. Consumers rely on a single global enum, but the file really encodes clock-tree topology plus gate control; notable risks are historical holes, overlapping display/audio concepts, and needing to track root/pred/podf/gate layers separately.
