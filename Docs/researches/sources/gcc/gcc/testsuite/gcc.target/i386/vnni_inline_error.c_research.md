# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vnni_inline_error.c

## Purpose
- Covers AVX-512 VNNI or related dot-product lowering, either validating successful auto-vectorization or confirming target mismatch diagnostics for VNNI-specific inlining paths.

## Important APIs/Data Structures
- Defines the executable test surface in `bar`.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O0 -mavx512vnni -mavx512vl -mno-popcnt`, which narrows the backend path under test.
- This file also encodes a negative-path oracle: the compiler is expected to report `inlining failed in call to 'always_inline' .* target specific option mismatch; called from here` at a precise source location.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O0 -mavx512vnni -mavx512vl -mno-popcnt`.
- Negative test signal: the compile is expected to emit `inlining failed in call to 'always_inline' .* target specific option mismatch`.
