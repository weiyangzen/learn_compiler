# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-altivec.s

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-altivec.s`
Purpose: opcode inventory for classic PowerPC AltiVec instructions. Single symbol `func` is a sequence of `.long`-encoded instructions with comments naming the decoded mnemonic, covering loads/stores, arithmetic, compares, permutes, and control-register ops. Integration role is disassembler/decoder coverage; risk is no runtime semantics are checked here.
