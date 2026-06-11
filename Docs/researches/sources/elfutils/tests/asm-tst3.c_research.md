# Research: sources/elfutils/tests/asm-tst3.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/asm-tst3.c`
- Purpose: extends subsection testing to symbol-table generation and symbol attributes.
- Important symbols: `asm_newsym` with global/weak/local bindings, `asm_addstrz`, and post-build verification of `.strtab`/`.symtab` entries via `gelf_getsym`.
- Dependencies: `libasm`, `libelf`, i386 backend.
- Integration role: tests symbol emission, symbol/string-table creation, local/global ordering, and section association.
- Risks: comments acknowledge symbol order can depend on hash-table organization, but the test still assumes a specific final mapping for most entries.
- Study notes: the expected `.symtab` contents reveal libasm’s symbol-order policy: locals before globals, all tied to section 1.
