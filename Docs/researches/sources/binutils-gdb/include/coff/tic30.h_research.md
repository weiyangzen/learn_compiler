# Research: sources/binutils-gdb/include/coff/tic30.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/tic30.h`
- Purpose and integration: TMS320C30 target-specific COFF header using the generic external COFF records. It mainly contributes the machine magic and relocation format/constants.
- Important symbols and risks: `TIC30MAGIC`, 16-byte `external_reloc`, and `R_TIC30_*` relocation codes. Comments mention z8k in one place, which looks like copied legacy text rather than target-specific guidance.
