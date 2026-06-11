# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/disasm-optim.S

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/disasm-optim.S`
Purpose: hand-preserved optimized assembly plus DWARF for disassembly/debug-info tests under inlining and location lists. Key symbols/config: optimized `main`, inlined `foo` from header, `.debug_*` sections, location list `LLST0`, globals `x`, `y`. Dependencies/integration: derived from compiled `disasm-optim.c`/`.h`; useful as a fixed binary-tooling specimen. Risks/study notes: x86-64/GCC-specific assembly and DWARF encodings; treat as ABI/debug-format artifact, not maintainable source logic.
