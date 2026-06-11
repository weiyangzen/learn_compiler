# Research: sources/bpf-next/arch/arm/mach-highbank/Makefile

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-highbank/Makefile`
- Purpose: build map for Highbank.
- Important symbols/config: always builds `highbank.o`, `system.o`, `smc.o`; adds `pm.o` under `CONFIG_PM_SLEEP`.
- Dependencies/integration/risk: clear split between platform registration, reset path, secure monitor shim, and suspend support.
