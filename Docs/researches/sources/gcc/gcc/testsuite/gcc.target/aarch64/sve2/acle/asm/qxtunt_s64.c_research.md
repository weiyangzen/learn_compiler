# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qxtunt_s64.c

## Purpose
This file is a GCC AArch64 SVE ACLE code-generation test for `qxtunt_s64.c`. It validates `signed-to-unsigned saturating narrowing into the top half of the destination` intrinsics for `svint64_t`, `svuint32_t` by matching generated assembly against the regex comments embedded above each test case. Each macro invocation pairs `svqxtunt_s64` with `svqxtunt` so the typed and overloaded ACLE entry points are expected to lower identically. The file deliberately spans tied-register cases, untied-register cases to stress both instruction selection and register allocation behavior.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`. These macros expand into tiny functions whose bodies are checked after compilation.
- Vector and scalar data shapes: `svint64_t`, `svuint32_t`.
- Typed intrinsics under test: `svqxtunt_s64`.
- Overloaded or generic entry points under test: `svqxtunt`.
- Expected backend instructions captured by the regex comments: `sqxtunt`, `mov`.

## Control Flow
- The file contains 3 macro-generated test functions and no runtime execution path; its “control flow” is the compile-time sequence from intrinsic expression to checked assembly output.
- The test matrix is organized around named tie permutations such as `tied1`, `tied2`, or `tied12`; separate `untied` cases.
- For each case, the surrounding comment declares the expected instruction sequence, then the macro body calls both intrinsic spellings, and the DejaGnu footer verifies that the emitted function body matches the expectation.

## Dependencies
- Header dependency: `test_sve_acle.h`. This header supplies the `TEST_*` macro framework and common SVE ACLE harness helpers.
- There is no in-file `#pragma GCC target`, so instruction availability is driven by the testsuite path, command-line target, and the harness configuration.
- DejaGnu directives are operational dependencies because they decide whether the file is assembled or compiled and whether `check-function-bodies` runs.

## Integration Points
- The source plugs into the GCC AArch64 SVE ACLE testsuite through the intrinsic spellings and through the `check-function-bodies` post-pass that inspects generated assembly.
- It integrates directly with `test_sve_acle.h`, which turns each `TEST_*` invocation into a concrete function signature and body with stable register naming conventions for pattern matching.

## Risks
- Primary risks: register allocation can produce multiple acceptable sequences, and this file explicitly documents some of those cases.

## Test/Build Signals
- DejaGnu signals present in the file: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Special annotations recorded in-source: `/* Bad RA choice: no preferred output sequence.  */`.
- A passing build should emit assembly matching the regex comments for `sqxtunt`, `mov`, along with any required helper moves or `movprfx` setup.
- There are no runtime assertions here. Success is determined by whether the compiler accepts the intrinsic forms under the selected target configuration and whether `check-function-bodies` matches every generated function.
