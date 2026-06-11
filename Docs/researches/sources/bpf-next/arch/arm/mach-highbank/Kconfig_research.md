# Research: sources/bpf-next/arch/arm/mach-highbank/Kconfig

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-highbank/Kconfig`
- Purpose: build-time config for Calxeda Highbank/Midway systems.
- Important symbols/config: `ARCH_HIGHBANK`; selects PSCI, GIC, L2X0, SCU/TWD, PL320 mailbox, SP804 timer, and DMA zone for LPAE.
- Dependencies/integration/risk: signals architecture relies on firmware/PSCI and secure monitor integration rather than bespoke SMP code in this subset.
