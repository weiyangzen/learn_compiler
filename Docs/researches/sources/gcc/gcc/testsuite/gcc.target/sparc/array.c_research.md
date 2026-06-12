# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/array.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_array8`, `test_array16`, `test_array32`.
- Builtins/APIs under test: `__builtin_vis_array16`, `__builtin_vis_array32`, `__builtin_vis_array8`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `test_array8`, `test_array16`, `test_array32` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mcpu=ultrasparc -mvis"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_array16`, `__builtin_vis_array32`, `__builtin_vis_array8`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `array8 %`, `array16 %`, `array32 %`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mcpu=ultrasparc -mvis"`.
- Final validation signals: `scan-assembler` on `array8 %`; `scan-assembler` on `array16 %`; `scan-assembler` on `array32 %`.
