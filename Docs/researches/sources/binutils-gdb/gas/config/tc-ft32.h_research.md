# Research: sources/binutils-gdb/gas/config/tc-ft32.h

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-ft32.h`
- Purpose: FT32 target configuration and linker-relaxation policy.
- Important symbols/config: `TC_FT32`, little-endian output, `TARGET_FORMAT "elf32-ft32"`, fatal placeholder macros for `md_estimate_size_before_relax` / `md_convert_frag`, custom `md_pcrel_from`, `TC_FORCE_RELOCATION`, `TC_VALIDATE_FIX_SUB`, `md_allow_local_subtract`.
- Integration role: tells GAS to preserve relocations in relaxable code/debug sections, validate symbol differences for relax, and avoid resolving same-section subtraction inside code when relaxation could change distances.
- Risks/study notes: the header shows that FT32 relaxation is linker-driven rather than assembler frag-conversion-driven; correctness relies on forcing relocations instead of fully resolving expressions locally.
