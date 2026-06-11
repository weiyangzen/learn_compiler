# Research: sources/bpf-next/arch/x86/events/Makefile

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/events/Makefile`
- Purpose and key symbols: top-level object selection for x86 perf events; always builds `core.o/probe.o/utils.o`, conditionally adds `rapl.o`, `msr.o`, and vendor subdirs.
- Dependencies, integration, risks, study notes: integrates Kconfig choices into the final PMU object graph; vendor directories are split by CPU family support.
