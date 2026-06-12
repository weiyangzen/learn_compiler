# Research: sources/gcc/gcc/testsuite/gcc.dg/gimplefe-error-16.c

## Purpose
This file is a GCC testsuite input focused on negative coverage for the `-fgimple` frontend and its parser/validator. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `PR c/121421`. The main executable surface is concentrated in main, b rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-fgimple", dg-error: "cannot be a nested".

## Important APIs/Data Structures
- Function definitions under test: main, b.
- GIMPLE-specific pseudo-syntax such as `__GIMPLE`, `__BB`, and `__MEM` is part of the API surface because the file is parsed by GCC's GIMPLE frontend rather than by ordinary C lowering.

## Control Flow
Control enters the interesting path through main, b. The file is largely straight-line, which is typical for reduced compiler regressions. For `-fgimple` tests the control-flow graph is often encoded explicitly with basic-block labels and SSA names, so the parser and validator are exercising a pre-lowered representation instead of ordinary C statements. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-fgimple", dg-error: "cannot be a nested".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. A local `main` makes the testcase self-driving, so code generation and the test oracle live in the same translation unit. GIMPLE frontend cases integrate with the alternate parser enabled by `-fgimple`, so they cover syntax and verification paths that normal C tests never touch. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/gimplefe-error-16.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. The `-fgimple` parser accepts a niche input language with strict invariants around SSA names, CFG labels, and memory references, making these tests especially sensitive to frontend-validator refactors.

## Test/Build Signals
Primary build/test signals: 10 source lines, 211 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. Because the file defines `main`, it can usually self-validate at runtime without a separate harness shim. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/gimplefe-error-16.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
