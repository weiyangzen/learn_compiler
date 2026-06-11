# Research: sources/binutils-gdb/gas/testsuite/gas/mt/msys.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/msys.s`
Purpose: exhaustive positive opcode/operand-keyword test for MorphoSys instructions. Symbols/config: large set of mnemonics plus predefined symbolic operands like `dup/xx`, `all/one`, `odd/even/oe`, `pm/xm`, `r/c`, `cb/rb`, `rt/br1/br2/cs`. Integration role: validates both opcodes and target-specific symbolic operand parsers, including case-insensitive keyword handling. Risks/study: this is effectively a grammar specification for many special operand domains.
