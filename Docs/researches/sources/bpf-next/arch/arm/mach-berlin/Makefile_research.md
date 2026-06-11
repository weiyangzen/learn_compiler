# Research: sources/bpf-next/arch/arm/mach-berlin/Makefile

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-berlin/Makefile`
- Purpose and role: build wiring for Berlin.
- Key symbols/config: always builds `berlin.o`; under SMP builds `headsmp.o` and `platsmp.o`.
- Dependencies, risks, study notes: `headsmp.S` and `platsmp.c` together define the reset-vector-based bringup ABI.
