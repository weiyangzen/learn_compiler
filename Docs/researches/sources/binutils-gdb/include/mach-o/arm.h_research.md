# Research: sources/binutils-gdb/include/mach-o/arm.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/mach-o/arm.h`
- Purpose: names Mach-O ARM relocation type numbers for BFD consumers.
- Important symbols/config: relocation IDs `BFD_MACH_O_ARM_RELOC_*` and Thumb-specific `BFD_MACH_O_THUMB_RELOC_BR22`; `THUMB_32BIT_BRANCH` is marked obsolete.
- Dependencies/integration: used alongside generic Mach-O relocation parsing in BFD; values must match Mach-O object encoding.
- Risks: these numeric constants are ABI data, not internal enums; wrong values corrupt relocation interpretation.
- Study notes: pairs with `mach-o/external.h` relocation bitfield layout and `mach-o/loader.h` CPU typing.
