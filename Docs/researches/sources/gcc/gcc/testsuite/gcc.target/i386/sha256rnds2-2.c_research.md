# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sha256rnds2-2.c

## Purpose
This file is a GCC `gcc.target/i386` SHA-256 intrinsic test. It is executed by DejaGnu in `run` mode so correctness is checked at runtime. The reproducer centers on target-specific entry points `_mm_set_epi32`, `_mm_sha256rnds2_epu32`.

## Important APIs/Data Structures
- Primary defined functions: `maj`, `s0`, `s1`, `compute_sha256rnds2`, `sha_test`.
- Target-specific APIs/builtins: `_mm_set_epi32`, `_mm_sha256rnds2_epu32`.
- Data structures/state: no nontrivial user-defined data structure; the test mostly relies on scalar locals and compiler metadata.
- ABI/target annotations: behavior is mostly controlled from DejaGnu options rather than in-source attributes/pragmas.

## Control Flow
Control flow is intentionally shallow: the defined helper(s) isolate the exact expression, builtin call, or ABI boundary that should trigger the target-specific behavior. Notable control constructs include `for`, which matters because the regression is exercised through that path rather than through a large program skeleton. Runtime variants terminate with `abort`/`__builtin_abort` when the computed result or host-side side effect deviates from the expected invariant.

## Dependencies
- Headers: `sha-check.h`, `m128-check.h`, `x86intrin.h`, `immintrin.h`.
- Harness/compiler dependencies: target options `-O2 -msha`; effective-target gates `sha`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.
- Helper/header integration: it depends on adjacent suite headers `sha-check.h`, `m128-check.h` rather than standing alone.

## Risks
- The main risk is silent drift in the exact optimization/backend condition the file was written to pin down, because the source is intentionally minimal.

## Test/Build Signals
- `dg-do`: run
- `dg-options`: `-O2 -msha`
- Effective-target requirements: `sha`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: no explicit scan pattern in this file.
- Runtime/build signals: uses `abort`/`__builtin_abort` as the failure oracle
