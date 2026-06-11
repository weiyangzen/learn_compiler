# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-case-insensitive.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-case-insensitive.c`
Purpose: checks case-insensitive or language-vs-symtab lookup behavior. `FUNC_lang` emits a label; `FUNC_symtab` exists only via ELF symbols, not inline asm markers.
Important symbols/configuration: `FUNC_lang_label`, two similarly prefixed functions, `main` calling both. Dependencies/integration: GDB can compare source-language lookup rules against raw symbol-table lookup. Risks/study notes: the comment about `.symtab` presence is key; absence of an asm label for `FUNC_symtab` is intentional.
