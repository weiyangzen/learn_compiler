# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fpaddsubi.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_fpadd16`, `test_fpadd16s`, `test_fpsub16`, `test_fpsub16s`, `test_fpadd32`, `test_fpadd32s`, `test_fpsub32`, `test_fpsub32s`.
- Builtins/APIs under test: `__builtin_vis_fpadd16`, `__builtin_vis_fpadd16s`, `__builtin_vis_fpadd32`, `__builtin_vis_fpadd32s`, `__builtin_vis_fpsub16`, `__builtin_vis_fpsub16s`, `__builtin_vis_fpsub32`, `__builtin_vis_fpsub32s`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(4`, `vector_size(8`.

## Control Flow
- Control enters through `test_fpadd16`, `test_fpadd16s`, `test_fpsub16`, `test_fpsub16s` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O -mcpu=ultrasparc -mvis"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fpadd16`, `__builtin_vis_fpadd16s`, `__builtin_vis_fpadd32`, `__builtin_vis_fpadd32s`, `__builtin_vis_fpsub16`, `__builtin_vis_fpsub16s`, `__builtin_vis_fpsub32`, `__builtin_vis_fpsub32s`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fpadd16 %`, `fpadd16s %`, `fpsub16 %`, `fpsub16s %`, `fpadd32 %`, `fpadd32s %`, and 2 more.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O -mcpu=ultrasparc -mvis"`.
- Final validation signals: `scan-assembler` on `fpadd16 %`; `scan-assembler` on `fpadd16s %`; `scan-assembler` on `fpsub16 %`; `scan-assembler` on `fpsub16s %`; `scan-assembler` on `fpadd32 %`; `scan-assembler` on `fpadd32s %`; `scan-assembler` on `fpsub32 %`; `scan-assembler` on `fpsub32s %`.
