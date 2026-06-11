# Research: sources/bpf-next/include/dt-bindings/clock/imx6qdl-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx6qdl-clock.h`
The i.MX6Q/DL binding is a major ABI header with hundreds of IDs for PLLs, PFDs, muxes, podfs, roots, and peripheral gates shared across Quad and DualLite/Solo variants. Important quirks include the shared value at `116` (`IMX6Q_CLK_ECSPI5` vs `IMX6DL_CLK_I2C4`) and the flat intermixing of topology and gates; study by clock family and variant-specific aliases.
