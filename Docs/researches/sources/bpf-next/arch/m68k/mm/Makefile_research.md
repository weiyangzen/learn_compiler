# Research: sources/bpf-next/arch/m68k/mm/Makefile

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/mm/Makefile`
Purpose: build selection for m68k MM code. `init.o` is always built; `cache.o`/`fault.o` depend on `CONFIG_MMU`, Motorola and ColdFire MMUs share `kmap.o`/`memory.o` with backend-specific `motorola.o` or `mcfmmu.o`, while Sun-3 uses `sun3kmap.o`/`sun3mmu.o`; `hwtest.o` is reused by Motorola and Sun-3. Integration note: object selection is architecture-path sensitive, so wrong Kconfig combinations change MM backend behavior entirely.
