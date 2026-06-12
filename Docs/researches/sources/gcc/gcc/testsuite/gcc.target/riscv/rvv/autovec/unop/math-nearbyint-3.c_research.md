# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/math-nearbyint-3.c

## Purpose
- This is a compile-only lowering test for `__builtin_nearbyintf`. Its role is to confirm that GCC vectorizes the unary operation and emits the expected RVV instruction pattern for the selected ABI, element type, and destination width.

## Important APIs/Data Structures
- The central API under test is `__builtin_nearbyintf`.
- `TEST_COND_UNARY_CALL` is the primary harness macro; the surrounding assembly expectations show that it generates a masked or conditional unary vector kernel.

## Control Flow
- There is no executable `main`; the file’s observable behavior is entirely through DejaGnu directives and the macro-expanded function body emitted during compilation.
- The embedded `check-function-bodies` comment defines the expected lowering sequence, including: `...`; `vfabs\.v\s+v[0-9]+,\s*v[0-9]+`; `vmflt\.vf\s+v0,\s*v[0-9]+,\s*[fa]+[0-9]+`; `frflags\s+[axt][0-9]+`; `vfcvt\.x\.f\.v\s+v[0-9]+,\s*v[0-9]+,\s*v0\.t`; `vfcvt\.f\.x\.v\s+v[0-9]+,\s*v[0-9]+,\s*v0\.t`; `fsflags\s+[axt][0-9]+`; `vfsgnj\.vv\s+v[0-9]+,v[0-9]+,v[0-9]+`; and additional trailing constraints.
- Compilation success is not the only signal: `dg-final` directives scan the resulting assembly or vectorizer dumps to confirm the intended lowering decision.

## Dependencies
- Direct include dependencies: `test-math.h`.
- The file depends on DejaGnu `dg-options` to select the exact RVV ISA, ABI, and optimization configuration: `-march=rv64gcv -mabi=lp64d -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math -fno-schedule-insns -fno-schedule-insns2`.
- Most executable structure comes from `test-math.h`; from call sites alone it clearly supplies the generated vector wrappers, initialization helpers, assertions, and rounding-mode helpers used here.

## Integration Points
- This file integrates with the testsuite as a `dg-do compile` case. The macro expansion in `test-math.h` creates the function body, and DejaGnu regexes tie that generated body to specific RVV instructions and mode-management sequences.
- Its integration point is architecture-specific: the file is targeted at RV64 semantics, so wide integer destinations or widening conversions are part of the contract.

## Risks
- The pervasive `-ffast-math` flag means the test is specifically about fast-math vector lowering; it does not guarantee the same instruction selection or edge-case behavior under strict IEEE modes.
- Because this file checks masked or conditional lowering, regressions in predicate handling could surface here even if the unconditional unary implementation still works.
- The expected assembly includes `vmerge.vvm`, which means the test is checking masked or conditional vectorized lowering rather than only the straight-line unary form.
- The assembly oracle checks floating-point exception flag save/restore instead of rounding-mode save/restore, matching `nearbyint` semantics.

## Test/Build Signals
- The primary build signal is `dg-do compile`.
- Compiler configuration is pinned by: `-march=rv64gcv -mabi=lp64d -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math -fno-schedule-insns -fno-schedule-insns2`.
- Post-build validation relies on: `check-function-bodies "**" ""`.
