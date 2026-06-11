# Research: sources/bpf-next/include/asm-generic/extable.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/extable.h`
- Purpose: generic exception-table entry definition and fault-fixup declaration.
- Key symbols: `struct exception_table_entry { insn, fixup; }`, extern `fixup_exception()`.
- Dependencies/integration: core fault handling uses these address pairs to redirect recoverable faults.
- Risks/study notes: layout is low-level ABI between assembler/linker-generated extables and runtime walkers.
