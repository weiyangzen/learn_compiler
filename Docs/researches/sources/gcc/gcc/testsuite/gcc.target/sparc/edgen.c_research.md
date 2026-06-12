# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/edgen.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_edge8n`, `test_edge8ln`, `test_edge16n`, `test_edge16ln`, `test_edge32n`, `test_edge32ln`.
- Builtins/APIs under test: `__builtin_vis_edge16ln`, `__builtin_vis_edge16n`, `__builtin_vis_edge32ln`, `__builtin_vis_edge32n`, `__builtin_vis_edge8ln`, `__builtin_vis_edge8n`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `test_edge8n`, `test_edge8ln`, `test_edge16n`, `test_edge16ln` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O -mcpu=ultrasparc3 -mvis"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_edge16ln`, `__builtin_vis_edge16n`, `__builtin_vis_edge32ln`, `__builtin_vis_edge32n`, `__builtin_vis_edge8ln`, `__builtin_vis_edge8n`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `edge8n %`, `edge8ln %`, `edge16n %`, `edge16ln %`, `edge32n %`, `edge32ln %`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O -mcpu=ultrasparc3 -mvis"`.
- Final validation signals: `scan-assembler` on `edge8n %`; `scan-assembler` on `edge8ln %`; `scan-assembler` on `edge16n %`; `scan-assembler` on `edge16ln %`; `scan-assembler` on `edge32n %`; `scan-assembler` on `edge32ln %`.
