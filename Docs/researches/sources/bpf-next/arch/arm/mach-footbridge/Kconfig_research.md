# Research: sources/bpf-next/arch/arm/mach-footbridge/Kconfig

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/Kconfig`
- Purpose: Kconfig entry for FootBridge-based ARMv4 systems, primarily EBSA285 and NetWinder.
- Important symbols/config: `ARCH_FOOTBRIDGE`, `ARCH_EBSA285_HOST`, `ARCH_NETWINDER`, always-on internal `FOOTBRIDGE`; selects PCI/ISA/timer support pieces and constrains to little-endian MMU ATAGS builds.
- Dependencies/integration/risk: build-time gating is strict and legacy-oriented; platform support assumes old ARM multi-v4 arrangements and machine types, so DT-era expectations do not apply here.
