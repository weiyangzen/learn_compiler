# Research: sources/bpf-next/tools/objtool/special.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/special.c`
- Purpose: parses ELF “special sections” describing runtime instruction alternatives/jump labels/exception-table redirects.
- Important symbols: `struct special_entry` table, `get_alt_entry()`, `special_get_alts()`, weak `arch_handle_alternative()`.
- Dependencies: arch special-section constants from `arch/special.h`, objtool ELF/warn helpers.
- Integration role: converts section entries plus relocations into normalized `struct special_alt` records consumed by analysis/livepatch code.
- Risks/study notes: parsing is relocation-driven; size mismatches or missing relocs are fatal. `_ASM_EXTABLE_EX` adjustment is a hard-coded special-case hack.
