# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fpadds.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_fpadds16`, `test_fpadds16s`, `test_fpsubs16`, `test_fpsubs16s`, `test_fpadds32`, `test_fpadds32s`, `test_fpsubs32`, `test_fpsubs32s`.
- Builtins/APIs under test: `__builtin_vis_fpadds16`, `__builtin_vis_fpadds16s`, `__builtin_vis_fpadds32`, `__builtin_vis_fpadds32s`, `__builtin_vis_fpsubs16`, `__builtin_vis_fpsubs16s`, `__builtin_vis_fpsubs32`, `__builtin_vis_fpsubs32s`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(4`, `vector_size(8`.

## Control Flow
- Control enters through `test_fpadds16`, `test_fpadds16s`, `test_fpsubs16`, `test_fpsubs16s` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mvis3"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fpadds16`, `__builtin_vis_fpadds16s`, `__builtin_vis_fpadds32`, `__builtin_vis_fpadds32s`, `__builtin_vis_fpsubs16`, `__builtin_vis_fpsubs16s`, `__builtin_vis_fpsubs32`, `__builtin_vis_fpsubs32s`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fpadds16 %`, `fpadds16s %`, `fpsubs16 %`, `fpsubs16s %`, `fpadds32 %`, `fpadds32s %`, and 2 more.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mvis3"`.
- Final validation signals: `scan-assembler` on `fpadds16 %`; `scan-assembler` on `fpadds16s %`; `scan-assembler` on `fpsubs16 %`; `scan-assembler` on `fpsubs16s %`; `scan-assembler` on `fpadds32 %`; `scan-assembler` on `fpadds32s %`; `scan-assembler` on `fpsubs32 %`; `scan-assembler` on `fpsubs32s %`.
