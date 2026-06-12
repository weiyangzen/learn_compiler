# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fshift.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_fsll16`, `test_fslas16`, `test_fsrl16`, `test_fsra16`, `test_fsll32`, `test_fslas32`, `test_fsrl32`, `test_fsra32`.
- Builtins/APIs under test: `__builtin_vis_fslas16`, `__builtin_vis_fslas32`, `__builtin_vis_fsll16`, `__builtin_vis_fsll32`, `__builtin_vis_fsra16`, `__builtin_vis_fsra32`, `__builtin_vis_fsrl16`, `__builtin_vis_fsrl32`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(8`.

## Control Flow
- Control enters through `test_fsll16`, `test_fslas16`, `test_fsrl16`, `test_fsra16` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mvis3"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fslas16`, `__builtin_vis_fslas32`, `__builtin_vis_fsll16`, `__builtin_vis_fsll32`, `__builtin_vis_fsra16`, `__builtin_vis_fsra32`, `__builtin_vis_fsrl16`, `__builtin_vis_fsrl32`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fsll16 %`, `fslas16 %`, `fsrl16 %`, `fsra16 %`, `fsll32 %`, `fslas32 %`, and 2 more.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mvis3"`.
- Final validation signals: `scan-assembler` on `fsll16 %`; `scan-assembler` on `fslas16 %`; `scan-assembler` on `fsrl16 %`; `scan-assembler` on `fsra16 %`; `scan-assembler` on `fsll32 %`; `scan-assembler` on `fslas32 %`; `scan-assembler` on `fsrl32 %`; `scan-assembler` on `fsra32 %`.
