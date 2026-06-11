# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/expand-psymtabs.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/expand-psymtabs.c`
Purpose: exercises partial symtab expansion across differently built variants. Key symbols/config: `#ifdef FIRST` switches file between `main` TU and `foo`/`bar` TU; breakpoint comment on `bar()` call inside `foo()`. Dependencies/integration: build system compiles same source in multiple modes. Risks/study notes: source meaning depends entirely on compile-time macro.
