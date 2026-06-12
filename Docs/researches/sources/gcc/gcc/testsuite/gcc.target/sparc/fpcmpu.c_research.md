# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fpcmpu.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_fpcmpule16`, `test_fpcmpugt16`, `test_fpcmpule32`, `test_fpcmpugt32`.
- Builtins/APIs under test: `__builtin_vis_fpcmpugt16`, `__builtin_vis_fpcmpugt32`, `__builtin_vis_fpcmpule16`, `__builtin_vis_fpcmpule32`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(8`.

## Control Flow
- Control enters through `test_fpcmpule16`, `test_fpcmpugt16`, `test_fpcmpule32`, `test_fpcmpugt32` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mvis4"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fpcmpugt16`, `__builtin_vis_fpcmpugt32`, `__builtin_vis_fpcmpule16`, `__builtin_vis_fpcmpule32`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fpcmpule16 %`, `fpcmpugt16 %`, `fpcmpule32 %`, `fpcmpugt32 %`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mvis4"`.
- Final validation signals: `scan-assembler` on `fpcmpule16 %`; `scan-assembler` on `fpcmpugt16 %`; `scan-assembler` on `fpcmpule32 %`; `scan-assembler` on `fpcmpugt32 %`.
