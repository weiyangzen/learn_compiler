# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fcmp.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_fcmple16`, `test_fcmple32`, `test_fcmpne16`, `test_fcmpne32`, `test_fcmpgt16`, `test_fcmpgt32`, `test_fcmpeq16`, `test_fcmpeq32`.
- Builtins/APIs under test: `__builtin_vis_fcmpeq16`, `__builtin_vis_fcmpeq32`, `__builtin_vis_fcmpgt16`, `__builtin_vis_fcmpgt32`, `__builtin_vis_fcmple16`, `__builtin_vis_fcmple32`, `__builtin_vis_fcmpne16`, `__builtin_vis_fcmpne32`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(8`.

## Control Flow
- Control enters through `test_fcmple16`, `test_fcmple32`, `test_fcmpne16`, `test_fcmpne32` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mcpu=ultrasparc -mvis"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fcmpeq16`, `__builtin_vis_fcmpeq32`, `__builtin_vis_fcmpgt16`, `__builtin_vis_fcmpgt32`, `__builtin_vis_fcmple16`, `__builtin_vis_fcmple32`, `__builtin_vis_fcmpne16`, `__builtin_vis_fcmpne32`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fpcmple16 %`, `fpcmple32 %`, `fpcmpne16 %`, `fpcmpne32 %`, `fpcmpgt16 %`, `fpcmpgt32 %`, and 2 more.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mcpu=ultrasparc -mvis"`.
- Final validation signals: `scan-assembler` on `fpcmple16 %`; `scan-assembler` on `fpcmple32 %`; `scan-assembler` on `fpcmpne16 %`; `scan-assembler` on `fpcmpne32 %`; `scan-assembler` on `fpcmpgt16 %`; `scan-assembler` on `fpcmpgt32 %`; `scan-assembler` on `fpcmpeq16 %`; `scan-assembler` on `fpcmpeq32 %`.
