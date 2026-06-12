# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/rax1_u64.c

## Purpose
This file is a GCC AArch64 SVE ACLE code-generation test for `rax1_u64.c`. It validates `SVE2 SHA3 RAX1 mixing` intrinsics for `svuint64_t` by matching generated assembly against the regex comments embedded above each test case. Each macro invocation pairs `svrax1_u64` with `svrax1` so the typed and overloaded ACLE entry points are expected to lower identically. The file deliberately spans tied-register cases, untied-register cases to stress both instruction selection and register allocation behavior.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_UNIFORM_Z`. These macros expand into tiny functions whose bodies are checked after compilation.
- Vector and scalar data shapes: `svuint64_t`.
- Typed intrinsics under test: `svrax1_u64`.
- Overloaded or generic entry points under test: `svrax1`.
- Expected backend instructions captured by the regex comments: `rax1`, `ret`.

## Control Flow
- The file contains 3 macro-generated test functions and no runtime execution path; its “control flow” is the compile-time sequence from intrinsic expression to checked assembly output.
- The test matrix is organized around named tie permutations such as `tied1`, `tied2`, or `tied12`; separate `untied` cases.
- For each case, the surrounding comment declares the expected instruction sequence, then the macro body calls both intrinsic spellings, and the DejaGnu footer verifies that the emitted function body matches the expectation.

## Dependencies
- Header dependency: `test_sve_acle.h`. This header supplies the `TEST_*` macro framework and common SVE ACLE harness helpers.
- In-file target requirements: `+sve2-sha3`.
- DejaGnu directives are operational dependencies because they decide whether the file is assembled or compiled and whether `check-function-bodies` runs.

## Integration Points
- The source plugs into the GCC AArch64 SVE ACLE testsuite through the intrinsic spellings and through the `check-function-bodies` post-pass that inspects generated assembly.
- It integrates directly with `test_sve_acle.h`, which turns each `TEST_*` invocation into a concrete function signature and body with stable register naming conventions for pattern matching.
- It also integrates with target gating. The local `dg-do` rules and any `#pragma GCC target` line ensure the file only demands instructions when the active toolchain advertises the required extension set.

## Risks
- Primary risks: feature gating must stay synchronized with the opcode family used in the file.

## Test/Build Signals
- DejaGnu signals present in the file: `/* { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } } */`; `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Special annotations recorded in-source: `/* { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } } */`.
- A passing build should emit assembly matching the regex comments for `rax1`, `ret`, along with any required helper moves or `movprfx` setup.
- There are no runtime assertions here. Success is determined by whether the compiler accepts the intrinsic forms under the selected target configuration and whether `check-function-bodies` matches every generated function.
