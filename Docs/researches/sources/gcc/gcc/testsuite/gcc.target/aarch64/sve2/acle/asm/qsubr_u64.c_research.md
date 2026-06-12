# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qsubr_u64.c

## Purpose
This file is a GCC AArch64 SVE ACLE code-generation test for `qsubr_u64.c`. It validates `saturating reverse subtract` intrinsics for `svuint64_t` by matching generated assembly against the regex comments embedded above each test case. Each macro invocation pairs `svqsubr_u64_m` with its overloaded companion so the typed and overloaded ACLE entry points are expected to lower identically. The file deliberately spans tied-register cases, untied-register cases, predication modes `_m`, `_z`, `_x`, scalar broadcast forms, immediate encodings to stress both instruction selection and register allocation behavior.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`. These macros expand into tiny functions whose bodies are checked after compilation.
- Vector and scalar data shapes: `svuint64_t`, `uint64_t`.
- Typed intrinsics under test: `svqsubr_u64_m`, `svqsubr_m`, `svqsubr_n_u64_m`, `svqsubr_u64_z`, `svqsubr_z`, `svqsubr_n_u64_z`, `svqsubr_u64_x`, `svqsubr_x`.
- Expected backend instructions captured by the regex comments: `uqsubr`, `mov`, `movprfx`, `uqsub`.
- Predicate state is represented through `p0`, with merge/zero semantics encoded by the `_m`, `_z`, and `_x` intrinsic suffixes and by helper setup instructions such as `movprfx`.

## Control Flow
- The file contains 33 macro-generated test functions and no runtime execution path; its “control flow” is the compile-time sequence from intrinsic expression to checked assembly output.
- The test matrix is organized around named tie permutations such as `tied1`, `tied2`, or `tied12`; separate `untied` cases; scalar-input variants via `w0` or `x0`; constant cases for `1`, `-2`, `127`, `128`, `255`, `256`, `511`, `512`, `65280`, `65535`; mode-specific forms `_m`, `_z`, `_x`.
- For each case, the surrounding comment declares the expected instruction sequence, then the macro body calls both intrinsic spellings, and the DejaGnu footer verifies that the emitted function body matches the expectation.

## Dependencies
- Header dependency: `test_sve_acle.h`. This header supplies the `TEST_*` macro framework and common SVE ACLE harness helpers.
- There is no in-file `#pragma GCC target`, so instruction availability is driven by the testsuite path, command-line target, and the harness configuration.
- DejaGnu directives are operational dependencies because they decide whether the file is assembled or compiled and whether `check-function-bodies` runs.

## Integration Points
- The source plugs into the GCC AArch64 SVE ACLE testsuite through the intrinsic spellings and through the `check-function-bodies` post-pass that inspects generated assembly.
- It integrates directly with `test_sve_acle.h`, which turns each `TEST_*` invocation into a concrete function signature and body with stable register naming conventions for pattern matching.

## Risks
- Primary risks: scalar broadcast lowering must preserve the intended lane width, especially in `w0`/`x0` cases; immediate-value canonicalization can invalidate regex expectations even when the semantic operation is unchanged; predicated forms depend on correct merge/zero behavior and on whether `movprfx` is required before the main opcode.

## Test/Build Signals
- DejaGnu signals present in the file: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- A passing build should emit assembly matching the regex comments for `uqsubr`, `mov`, `movprfx`, `uqsub`, along with any required helper moves or `movprfx` setup.
- There are no runtime assertions here. Success is determined by whether the compiler accepts the intrinsic forms under the selected target configuration and whether `check-function-bodies` matches every generated function.
