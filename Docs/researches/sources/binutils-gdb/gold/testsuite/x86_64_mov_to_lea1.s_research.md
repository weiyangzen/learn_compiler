# Research: sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea1.s

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea1.s`
- Purpose: minimal test input for relaxing `movq foo@GOTPCREL(%rip), reg` into `lea`.
- Important symbols/configuration: defines global function `foo`, global entry `_start`, and emits two loads into `%rax` and `%r26`.
- Dependencies: x86-64 ELF assembler syntax with `@GOTPCREL` relocation support.
- Integration role: feeds the corresponding stdout check in `x86_64_mov_to_lea.sh`; visible structure suggests “defined function symbol, externally visible”.
- Risks: relies on architecture/toolchain accepting `%r26`, which makes this test sensitive to assembler/disassembler register naming support.
- Study notes: compare this with cases 3 and 4 to isolate the effect of symbol binding/visibility.
