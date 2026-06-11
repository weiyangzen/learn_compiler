# Research: sources/bpf-next/arch/arm/mach-zynq/Makefile

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-zynq/Makefile`
- Purpose: build rules for Zynq machine support.
- Important symbols/config: always links `common.o`, `slcr.o`, `pm.o`; conditionally links `headsmp.o` and `platsmp.o`.
- Dependencies/integration: SLCR and PM are baseline even without SMP.
- Risks/study notes: assembly trampoline is only built for SMP.
