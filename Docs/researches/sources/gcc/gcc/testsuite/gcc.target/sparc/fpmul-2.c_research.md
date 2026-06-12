# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fpmul-2.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `foo1`, `foo1_1`, `foo1_2`, `foo2`, `foo3`.
- Builtins/APIs under test: `__builtin_vis_fmul8x16`, `__builtin_vis_fmul8x16al`, `__builtin_vis_fmul8x16au`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(4`, `vector_size(8`.

## Control Flow
- Control enters through `foo1`, `foo1_1`, `foo1_2`, `foo2` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mcpu=ultrasparc -mvis -O1 -fdump-tree-optimized"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fmul8x16`, `__builtin_vis_fmul8x16al`, `__builtin_vis_fmul8x16au`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler-not`, `scan-tree-dump` against patterns such as `fmul8x16 %`, `{ 0, 0, 0, 0 }`, `{ 1, 2, 4, 8 }`, `{ 255, 510, 1020, 32639 }`, `fmul8x16au %`, `{ 1, 2, 3, 4 }`, and 2 more.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Dump-string expectations are optimization-pass sensitive and may need updates after harmless middle-end transformations change textual IR.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mcpu=ultrasparc -mvis -O1 -fdump-tree-optimized"`.
- Final validation signals: `scan-assembler-not` on `fmul8x16 %`; `scan-tree-dump` on `{ 0, 0, 0, 0 }`; `scan-tree-dump` on `{ 1, 2, 4, 8 }`; `scan-tree-dump` on `{ 255, 510, 1020, 32639 }`; `scan-assembler-not` on `fmul8x16au %`; `scan-tree-dump` on `{ 1, 2, 3, 4 }`; `scan-assembler-not` on `fmul8x16al %`; `scan-tree-dump` on `{ 2, 4, 6, 8 }`.
