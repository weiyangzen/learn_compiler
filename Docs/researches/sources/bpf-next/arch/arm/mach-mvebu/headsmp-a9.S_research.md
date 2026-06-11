# Research: sources/bpf-next/arch/arm/mach-mvebu/headsmp-a9.S

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/headsmp-a9.S`
- Secondary CPU entry point for Cortex-A9-based MVEBU SoCs. It sets endianness for BE8, calls `armada_38x_scu_power_up`, then jumps into generic `secondary_startup`.
- Integration role: this is the assembly bridge between SoC-specific power-up and normal ARM secondary boot.
