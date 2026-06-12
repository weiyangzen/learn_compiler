# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fhalve.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_fhadds`, `test_fhaddd`, `test_fhsubs`, `test_fhsubd`, `test_fnhadds`, `test_fnhaddd`.
- Builtins/APIs under test: `__builtin_vis_fhaddd`, `__builtin_vis_fhadds`, `__builtin_vis_fhsubd`, `__builtin_vis_fhsubs`, `__builtin_vis_fnhaddd`, `__builtin_vis_fnhadds`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `test_fhadds`, `test_fhaddd`, `test_fhsubs`, `test_fhsubd` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mvis3"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fhaddd`, `__builtin_vis_fhadds`, `__builtin_vis_fhsubd`, `__builtin_vis_fhsubs`, `__builtin_vis_fnhaddd`, `__builtin_vis_fnhadds`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fhadds %`, `fhaddd %`, `fhsubs %`, `fhsubd %`, `fnhadds %`, `fnhaddd %`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mvis3"`.
- Final validation signals: `scan-assembler` on `fhadds %`; `scan-assembler` on `fhaddd %`; `scan-assembler` on `fhsubs %`; `scan-assembler` on `fhsubd %`; `scan-assembler` on `fnhadds %`; `scan-assembler` on `fnhaddd %`.
