# Research: sources/gcc/gcc/testsuite/gcc.dg/fpermitted-flt-eval-methods_2.c

## Purpose
This file is a GCC testsuite input focused on `__FLT_EVAL_METHOD__` values permitted by the selected C language mode. It is wired for `run` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test that we only see the C99/C11 values for __FLT_EVAL_METHOD__ if we are compiling with -fpermitted-flt-eval-methods=c11.`. The main executable surface is concentrated in main rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: run, dg-options: "-fpermitted-flt-eval-methods=c11".

## Important APIs/Data Structures
- Function definitions under test: main.

## Control Flow
Control enters the interesting path through main. The visible control constructs are 1 `if`, 1 `for`, 1 `switch`, 4 `case`, 2 `return`. Run-mode tests typically encode success as reaching `return 0` without hitting an inline assertion or mismatched value check.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: run, dg-options: "-fpermitted-flt-eval-methods=c11".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `run` defining the primary harness phase. A local `main` makes the testcase self-driving, so code generation and the test oracle live in the same translation unit. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/fpermitted-flt-eval-methods_2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
The main maintenance risk is regression drift in a very narrow ``__FLT_EVAL_METHOD__` values permitted by the selected C language mode` corner case, where even a small change in folding, warning selection, or target gating can alter the expected signal.

## Test/Build Signals
Primary build/test signals: 19 source lines, 386 bytes, mode `run`, and 2 captured directive categories. Because the file defines `main`, it can usually self-validate at runtime without a separate harness shim. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/fpermitted-flt-eval-methods_2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
