# Research: sources/bpf-next/drivers/clk/microchip/Kconfig

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/microchip/Kconfig`
- Purpose/integration: Declares Microchip clock-driver build options. `COMMON_CLK_PIC32` is auto-enabled for `MACH_PIC32`; `MCHP_CLK_MPFS` is a selectable PolarFire SoC clock driver depending on `ARCH_MICROCHIP || COMPILE_TEST` and `MFD_SYSCON`, and selects `AUXILIARY_BUS` plus `REGMAP_MMIO`.
- Important details/risks: This file is the build-time feature gate for the Microchip subtree; `default y` on MPFS means the driver is usually present in relevant kernels. Dependency mismatches here directly control whether DT compatibles in the corresponding C files will ever probe.
