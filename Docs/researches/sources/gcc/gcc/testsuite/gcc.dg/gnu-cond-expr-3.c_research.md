# Research: sources/gcc/gcc/testsuite/gcc.dg/gnu-cond-expr-3.c

## Purpose
This file is a GCC testsuite input focused on GNU conditional-expression extensions such as omitted middle operands. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test diagnostic for GNU extension: omitting middle term of conditional expression. Test with -pedantic-errors.`. The main executable surface is concentrated in f rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-std=gnu99 -pedantic-errors", dg-error: "ISO C forbids omitting the middle term of a '\\?:' expression".

## Important APIs/Data Structures
- Function definitions under test: f.

## Control Flow
Control enters the interesting path through f. The visible control constructs are 1 `for`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-std=gnu99 -pedantic-errors", dg-error: "ISO C forbids omitting the middle term of a '\\?:' expression".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/gnu-cond-expr-3.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior.

## Test/Build Signals
Primary build/test signals: 13 source lines, 385 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/gnu-cond-expr-3.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
