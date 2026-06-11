# Research: sources/elfutils/tests/asm-tst1.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/asm-tst1.c`
- Purpose: verifies basic assembler-context output for two empty sections and `.shstrtab`.
- Important symbols: uses `asm_begin`, `asm_newscn`, `asm_align`, `asm_end`; compares produced ELF header against `expected_ehdr` and validates section metadata by reading the file back with `libelf`.
- Dependencies: `libasm`, backend opened via `ebl_openbackend_machine(EM_386)`, `libelf`.
- Integration role: foundational smoke test for object creation, alignment, and section naming.
- Risks: exact-offset assertions make it sensitive to assembler layout changes; only checks a very small 32-bit i386 case.
- Study notes: read alongside later `asm-tst*` files as the baseline for assembler API behavior.
