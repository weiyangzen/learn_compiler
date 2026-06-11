# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips16-extend-insn.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips16-extend-insn.s`
Purpose: exhaustive MIPS16 `extend`-prefix coverage across many instruction classes. Key symbols/config: repeated `extend 0x123` before arithmetic, branches, shifts, loads/stores, stack adjustments, save/restore, jumps, compare, sign/zero-extend, multiply/divide, and 64-bit forms; grouped by comments naming the major format. Integration: stresses objdump’s decoding of extended-immediate MIPS16 instructions. Risks/study: breadth is the point; pseudo-instruction expansion and exact immediate-range boundaries are the main things to inspect.
