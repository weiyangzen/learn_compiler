# Research: sources/binutils-gdb/include/coff/arm.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/arm.h`
- Purpose and integration: ARM COFF/PE target header. It adds ARM-specific file-flag semantics, accepted magic numbers, NT defaults, and relocation record layout.
- Important symbols and risks: `F_INTERWORK`, APCS/float/PIC flags, `ARMMAGIC` plus PE/Thumb/ARMv7 magics, `ARMBADMAG`, and `struct external_reloc` with a WinCE/non-WinCE shape switch. Risks are duplicated flag names with different comments/meanings, invented legacy magic numbers, and target behavior changing under `ARM_WINCE`.
