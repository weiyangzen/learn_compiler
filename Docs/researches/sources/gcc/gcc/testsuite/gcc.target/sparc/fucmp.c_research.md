# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fucmp.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_fucmple8`, `test_fucmpne8`, `test_fucmpgt8`, `test_fucmpeq8`.
- Builtins/APIs under test: `__builtin_vis_fucmpeq8`, `__builtin_vis_fucmpgt8`, `__builtin_vis_fucmple8`, `__builtin_vis_fucmpne8`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(8`.

## Control Flow
- Control enters through `test_fucmple8`, `test_fucmpne8`, `test_fucmpgt8`, `test_fucmpeq8` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mvis3b"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fucmpeq8`, `__builtin_vis_fucmpgt8`, `__builtin_vis_fucmple8`, `__builtin_vis_fucmpne8`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fpcmpule8 %`, `fpcmpne8 %`, `fpcmpugt8 %`, `fpcmpeq8 %`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mvis3b"`.
- Final validation signals: `scan-assembler` on `fpcmpule8 %`; `scan-assembler` on `fpcmpne8 %`; `scan-assembler` on `fpcmpugt8 %`; `scan-assembler` on `fpcmpeq8 %`.
