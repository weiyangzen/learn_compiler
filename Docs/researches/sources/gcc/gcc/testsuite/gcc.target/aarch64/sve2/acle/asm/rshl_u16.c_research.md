# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/rshl_u16.c

## Purpose
This file is a GCC AArch64 SVE ACLE code-generation test for `rshl_u16.c`. It validates `rounded variable shift left/right` intrinsics for `svint16_t`, `svuint16_t` by matching generated assembly against the regex comments embedded above each test case. Each macro invocation pairs `svrshl_u16_m` with its overloaded companion so the typed and overloaded ACLE entry points are expected to lower identically. The file deliberately spans tied-register cases, untied-register cases, predication modes `_m`, `_z`, `_x`, scalar broadcast forms, immediate encodings to stress both instruction selection and register allocation behavior.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`. These macros expand into tiny functions whose bodies are checked after compilation.
- Vector and scalar data shapes: `svint16_t`, `svuint16_t`, `int16_t`.
- Typed intrinsics under test: `svrshl_u16_m`, `svrshl_m`, `svrshl_n_u16_m`, `svrshl_u16_z`, `svrshl_z`, `svrshl_n_u16_z`, `svrshl_u16_x`, `svrshl_x`.
- Expected backend instructions captured by the regex comments: `urshl`, `mov`, `movprfx`, `urshr`, `lsl`, `urshlr`, `add`.
- Predicate state is represented through `p0`, with merge/zero semantics encoded by the `_m`, `_z`, and `_x` intrinsic suffixes and by helper setup instructions such as `movprfx`.

## Control Flow
- The file contains 39 macro-generated test functions and no runtime execution path; its “control flow” is the compile-time sequence from intrinsic expression to checked assembly output.
- The test matrix is organized around named tie permutations such as `tied1`, `tied2`, or `tied12`; separate `untied` cases; scalar-input variants via `w0` or `x0`; constant cases for `-16`, `-2`, `-1`, `1`, `2`, `15`; mode-specific forms `_m`, `_z`, `_x`.
- For each case, the surrounding comment declares the expected instruction sequence, then the macro body calls both intrinsic spellings, and the DejaGnu footer verifies that the emitted function body matches the expectation.

## Dependencies
- Header dependency: `test_sve_acle.h`. This header supplies the `TEST_*` macro framework and common SVE ACLE harness helpers.
- There is no in-file `#pragma GCC target`, so instruction availability is driven by the testsuite path, command-line target, and the harness configuration.
- DejaGnu directives are operational dependencies because they decide whether the file is assembled or compiled and whether `check-function-bodies` runs.

## Integration Points
- The source plugs into the GCC AArch64 SVE ACLE testsuite through the intrinsic spellings and through the `check-function-bodies` post-pass that inspects generated assembly.
- It integrates directly with `test_sve_acle.h`, which turns each `TEST_*` invocation into a concrete function signature and body with stable register naming conventions for pattern matching.

## Risks
- Primary risks: some cases are already marked `xfail`, so they reflect known backend mismatches or unstable expectations; scalar broadcast lowering must preserve the intended lane width, especially in `w0`/`x0` cases; immediate-value canonicalization can invalidate regex expectations even when the semantic operation is unchanged; predicated forms depend on correct merge/zero behavior and on whether `movprfx` is required before the main opcode.

## Test/Build Signals
- DejaGnu signals present in the file: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Special annotations recorded in-source: `** rshl_w0_u16_m_untied:: { xfail *-*-*}`.
- A passing build should emit assembly matching the regex comments for `urshl`, `mov`, `movprfx`, `urshr`, `lsl`, `urshlr`, `add`, along with any required helper moves or `movprfx` setup.
- There are no runtime assertions here. Success is determined by whether the compiler accepts the intrinsic forms under the selected target configuration and whether `check-function-bodies` matches every generated function.
