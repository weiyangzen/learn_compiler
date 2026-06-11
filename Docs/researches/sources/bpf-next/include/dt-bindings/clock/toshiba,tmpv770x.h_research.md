# Research: sources/bpf-next/include/dt-bindings/clock/toshiba,tmpv770x.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/toshiba,tmpv770x.h`
Purpose: clock and reset binding IDs for Toshiba TMPV770X, split into a small PLL namespace, a much larger clock namespace, and a reset namespace. Important symbols include PLL IDs (`TMPV770X_PLL_*`), clocks for CPU, DDRC, PCIe, Ethernet, serial buses, watchdogs, PMU/TMU, display/video/image pipelines, DNN/HWA/DSP, and reset IDs for the corresponding blocks. Dependencies/integration: device-tree consumers must target the correct namespace depending on whether they are programming a PLL, a leaf clock, or a reset line. Risks/study notes: numbering restarts separately for PLLs, clocks, and resets, so cross-controller confusion is possible; there are also near-duplicate names like `DDRC0_APBCLK` vs `DDR0_APBCLKCLK` that deserve careful reading.
