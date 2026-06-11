# Research: sources/bpf-next/arch/arm/mach-rpc/Kconfig

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/Kconfig`
Defines legacy `ARCH_RPC` with many hard constraints (old GCC range, little-endian, ATAGS, MMU, no overlapping archs) and selects Acorn/RiscPC-specific subsystems. The dependency set highlights how non-generic and maintenance-sensitive this platform is.
