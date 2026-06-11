# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/vector-insns.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/vector-insns.s`
Purpose: exhaustive positive sweep for standard RISC-V vector instructions: configuration ops, unit/strided/indexed loads-stores, segmented and fault-only-first variants, integer and FP arithmetic, reductions, mask ops, moves, slides, gathers, compress, widening/narrowing conversions, and many aliases. Important config includes `vsetvli/vsetivli` with raw and symbolic encodings, masked/unmasked forms, immediate edge values, and numerous alias comments; dependencies are the full vector parser, alias expander, operand validators, and mask semantics. Integration role is one of the main acceptance lockfiles for vector ISA support; risk is high because almost every vector operand shape appears here. Study note: treat it as a grammar corpus rather than a behavioral program.
