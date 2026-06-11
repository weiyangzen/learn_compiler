# Research: sources/bpf-next/arch/mips/mti-malta/Makefile

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mti-malta/Makefile`
- Purpose: build list for Malta platform support.
- Important symbols/config: builds `malta-dtshim.o`, init/irq/memory/platform/setup/time objects; adds `scripts/dtc/libfdt` include path specifically for `malta-dtshim.o`.
- Dependencies/integration: declares the Malta board-support package and the FDT shim’s libfdt dependency.
- Risks/study notes: only `malta-dtshim.o` gets the extra include path, which is an important hint about local libfdt API usage.
