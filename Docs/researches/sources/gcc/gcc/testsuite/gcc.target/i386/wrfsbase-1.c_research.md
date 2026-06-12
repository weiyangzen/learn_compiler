# Research: sources/gcc/gcc/testsuite/gcc.target/i386/wrfsbase-1.c

## Purpose
- Validates FS base write intrinsics or builtins and their gating on the required x86 feature bits.

## Important APIs/Data Structures
- Includes `immintrin.h` to reach target intrinsics or shared test harness helpers.
- Defines the executable test surface in `write_fs_base32`.
- Important compiler-exposed entry points are `_fs_base32, _writefsbase_u32`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -mfsgsbase`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "wrfsbase\[ \t]+(%|)(edi|ecx)"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- Direct source dependencies are the included headers `immintrin.h`.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2 -mfsgsbase`.
- Primary pass/fail signal: `scan-assembler "wrfsbase\[ \t]+(%|)(edi|ecx)"`.
