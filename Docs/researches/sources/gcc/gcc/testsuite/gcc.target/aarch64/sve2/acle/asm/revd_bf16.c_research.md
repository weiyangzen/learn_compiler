# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/revd_bf16.c

## Purpose
This file is a GCC AArch64 SVE ACLE code-generation test for `revd_bf16.c`. It validates `doubleword reverse` intrinsics for `svbfloat16_t` by matching generated assembly against the regex comments embedded above each test case. Each macro invocation pairs `svrevd_bf16_m` with its overloaded companion so the typed and overloaded ACLE entry points are expected to lower identically. The file deliberately spans tied-register cases, untied-register cases, predication modes `_m`, `_z`, `_x` to stress both instruction selection and register allocation behavior.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_UNIFORM_Z`. These macros expand into tiny functions whose bodies are checked after compilation.
- Vector and scalar data shapes: `svbfloat16_t`.
- Typed intrinsics under test: `svrevd_bf16_m`, `svrevd_m`, `svrevd_bf16_z`, `svrevd_z`, `svrevd_bf16_x`, `svrevd_x`.
- Expected backend instructions captured by the regex comments: `mov`, `movi?`.
- Predicate state is represented through `p0`, with merge/zero semantics encoded by the `_m`, `_z`, and `_x` intrinsic suffixes and by helper setup instructions such as `movprfx`.

## Control Flow
- The file contains 8 macro-generated test functions and no runtime execution path; its “control flow” is the compile-time sequence from intrinsic expression to checked assembly output.
- The test matrix is organized around named tie permutations such as `tied1`, `tied2`, or `tied12`; separate `untied` cases; mode-specific forms `_m`, `_z`, `_x`.
- For each case, the surrounding comment declares the expected instruction sequence, then the macro body calls both intrinsic spellings, and the DejaGnu footer verifies that the emitted function body matches the expectation.

## Dependencies
- Header dependency: `test_sve_acle.h`. This header supplies the `TEST_*` macro framework and common SVE ACLE harness helpers.
- In-file target requirements: `+sve2p1`.
- DejaGnu directives are operational dependencies because they decide whether the file is assembled or compiled and whether `check-function-bodies` runs.

## Integration Points
- The source plugs into the GCC AArch64 SVE ACLE testsuite through the intrinsic spellings and through the `check-function-bodies` post-pass that inspects generated assembly.
- It integrates directly with `test_sve_acle.h`, which turns each `TEST_*` invocation into a concrete function signature and body with stable register naming conventions for pattern matching.
- It also integrates with target gating. The local `dg-do` rules and any `#pragma GCC target` line ensure the file only demands instructions when the active toolchain advertises the required extension set.

## Risks
- Primary risks: register allocation can produce multiple acceptable sequences, and this file explicitly documents some of those cases; predicated forms depend on correct merge/zero behavior and on whether `movprfx` is required before the main opcode; feature gating must stay synchronized with the opcode family used in the file.

## Test/Build Signals
- DejaGnu signals present in the file: `/* { dg-do assemble { target aarch64_asm_sve2p1_ok } } */`; `/* { dg-do compile { target { ! aarch64_asm_sve2p1_ok } } } */`; `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Special annotations recorded in-source: `/* Awkward register allocation.  Don't require specific output.  */`.
- A passing build should emit assembly matching the regex comments for `mov`, `movi?`, along with any required helper moves or `movprfx` setup.
- There are no runtime assertions here. Success is determined by whether the compiler accepts the intrinsic forms under the selected target configuration and whether `check-function-bodies` matches every generated function.
