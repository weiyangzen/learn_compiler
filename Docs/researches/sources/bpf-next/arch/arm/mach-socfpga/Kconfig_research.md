# Research: sources/bpf-next/arch/arm/mach-socfpga/Kconfig

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/Kconfig`
Kconfig for Intel/Altera SoCFPGA ARM platforms, selecting reset/GIC/L2C/SCU infrastructure and optional `SOCFPGA_SUSPEND`. It is build-time policy only; study the split between base platform enablement and suspend-specific OCRAM/self-refresh support.
