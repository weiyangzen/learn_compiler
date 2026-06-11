# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/disasm-optim.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/disasm-optim.c`
Purpose: source counterpart for optimized disassembly tests. Key symbols/config: `volatile int x, y;`, `x = foo(y);`. Dependencies/integration: depends on inline `foo` from `disasm-optim.h`; optimized build should inline it. Risks/study notes: almost all interesting behavior emerges only after optimization and DWARF emission.
