# Research: sources/binutils-gdb/gas/config/tc-fr30.h

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-fr30.h`
- Purpose: FR30 target configuration.
- Important symbols/config: `TC_FR30`, big-endian ELF32 FR30, `md_apply_fix gas_cgen_md_apply_fix`, `TC_GENERIC_RELAX_TABLE md_relax_table`, `MD_PCREL_FROM_SECTION`.
- Integration role: installs FR30-specific fix-adjustability and the special `TC_START_LABEL` hook that delegates to `fr30_is_colon_insn` before treating `:` as a label delimiter.
- Risks/study notes: parsing correctness for `ldi:8` / delay-slot forms depends on this header hook, not just the `.c` file.
