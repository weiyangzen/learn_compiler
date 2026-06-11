# Research: sources/elfutils/libasm/asm_newsym.c

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libasm/asm_newsym.c`
Purpose: defines symbols at the current offset in a section, optionally synthesizing temporary local labels. Important symbols: `asm_newsym`, temp label format `.L%07u`, duplicate detection via `asm_symbol_tab_insert`, text-mode directive emission. Dependencies: `libasmP.h`, `system.h`, `dwelf_strtab`, `elf_hash`. Integration role: main symbol-definition API for libasm section content. Risks/study notes: temporary symbol counter increments under the context lock; only non-temp, non-private names contribute to `nsymbol_tab`.
