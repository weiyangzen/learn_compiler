# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu.s`
- Purpose: acceptance test for SH-2A without FPU support, covering its larger integer/control-flow extension set and 32-bit encodings.
- Important symbols/configuration: label `sh2a_nofpu:`; notable additions include `ldc/stc` with `TBR`, delayed-control variants (`jsr/n`, `rts/n`, `rtv/n`), banked-memory ops (`ldbank`, `stbank`, `resbank`), bit-manipulation forms (`bclr`, `bset`, `bld`, `bst`, `band*`, `bor*`, `bxor*`), saturation/clip ops, and wide-immediate or wide-displacement instructions marked with `arch_op32` such as `movi20`, `movi20s`, and 12-bit displacement loads/stores.
- Dependencies/integration role: exercises assembler support for mixed 16-bit and 32-bit SH-2A encodings; inline operand macros like `DISP1_12BY4`, `IMM0_20`, and `A_DISP2_TBR` are visible evidence that the generator is validating nontrivial encoding families.
- Risks/study notes: the duplicated source text `movml.l ...` lines annotated as `movmu.l` show that accepted syntax and opcode identity are not always one-to-one in these generated tests, so reading the comment payload matters. `arch_op32` forms are especially sensitive because mis-sizing or alignment bugs can break encoding while still looking syntactically similar.
