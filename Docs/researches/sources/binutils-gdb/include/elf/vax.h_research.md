# Research: sources/binutils-gdb/include/elf/vax.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/vax.h`
- Purpose: VAX relocation definitions plus a few `e_flags` bits for non-PIC and floating-point instruction usage.
- Integration role: Small but complete ABI numbering source for VAX ELF.
- Risks/study notes: Only a subset of GOT/PLT-style relocs is present compared with larger ELF targets, so generic relocation assumptions from other architectures will not transfer cleanly.
