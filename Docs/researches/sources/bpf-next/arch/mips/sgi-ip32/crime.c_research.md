# Research: sources/bpf-next/arch/mips/sgi-ip32/crime.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/crime.c`
- Purpose: early CRIME/MACE mapping and CRIME error-interrupt handlers.
- Key symbols: globals `crime`, `mace`, exported `mace`, `crime_init()`, `crime_memerr_intr()`, `crime_cpuerr_intr()`.
- Dependencies/integration: maps MACE I/O space and the CRIME/MACE register blocks, prints controller ID/revision, and services CRIME memory/CPU error interrupts requested by the IRQ code.
- Risks/study notes: memory errors can panic depending on status bits. `crime_init()` does not check `ioremap()` results in visible code.
