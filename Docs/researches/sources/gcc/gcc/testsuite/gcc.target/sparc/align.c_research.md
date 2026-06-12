# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/align.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `foo1`, `foo2`, `foo3`, `foo4`, `foo5`.
- Builtins/APIs under test: `__builtin_vis_alignaddr`, `__builtin_vis_faligndatadi`, `__builtin_vis_faligndatav2si`, `__builtin_vis_faligndatav4hi`, `__builtin_vis_faligndatav8qi`.
- Important data structures: typedefs `int64_t`; GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(8`.

## Control Flow
- Control enters through `foo1`, `foo2`, `foo3`, `foo4` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mcpu=ultrasparc -mvis"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_alignaddr`, `__builtin_vis_faligndatadi`, `__builtin_vis_faligndatav2si`, `__builtin_vis_faligndatav4hi`, `__builtin_vis_faligndatav8qi`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler`, `scan-assembler-times` against patterns such as `faligndata`, `alignaddr.*%g0`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mcpu=ultrasparc -mvis"`.
- Final validation signals: `scan-assembler-times` on `faligndata`; `scan-assembler` on `alignaddr.*%g0`.
