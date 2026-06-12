# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fexpand-2.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Builtins/APIs under test: `__builtin_vis_fexpand`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(4`, `vector_size(8`.

## Control Flow
- Control enters through `foo` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O1 -mcpu=ultrasparc -mvis -fdump-tree-optimized"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fexpand`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-tree-dump` against patterns such as `{ 16, 32, 64, 128 }`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Dump-string expectations are optimization-pass sensitive and may need updates after harmless middle-end transformations change textual IR.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O1 -mcpu=ultrasparc -mvis -fdump-tree-optimized"`.
- Final validation signals: `scan-tree-dump` on `{ 16, 32, 64, 128 }`.
