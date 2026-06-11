# Research: sources/elfutils/tests/asm-tst7.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/asm-tst7.c`
- Purpose: verifies common-symbol emission.
- Important symbols: `asm_newcomsym("commsym", 4, 16)` should produce one symbol with `st_shndx == SHN_COMMON`, size 4, alignment encoded in `st_value == 16`.
- Dependencies: `libasm`, `libelf`, i386 backend.
- Integration role: focused ABI check for common-symbol semantics in libasm output.
- Risks: traverses sections until it finds `SHT_SYMTAB`; assumes exactly one non-null symbol.
- Study notes: a compact test for one ELF convention that is easy to regress when refactoring symbol emission.
