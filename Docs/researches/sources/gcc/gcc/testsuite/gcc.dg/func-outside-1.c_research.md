# Research: sources/gcc/gcc/testsuite/gcc.dg/func-outside-1.c

## Purpose
This file is a GCC testsuite input focused on diagnostics for function definitions or declarations in invalid locations. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test for rejection of __func__ outside a function (GNU extensions are OK there). Test with no special options.`. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-fshow-column", dg-warning: "17:'__func__' is not defined outside of function scope" "undef".

## Important APIs/Data Structures
- File-scope state involved in the oracle: a, b, c.

## Control Flow
Control flow is intentionally minimal because the testcase reduces the problem to declaration-level or expression-level semantics. The visible control constructs are 1 `for`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-fshow-column", dg-warning: "17:'__func__' is not defined outside of function scope" "undef".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/func-outside-1.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior.

## Test/Build Signals
Primary build/test signals: 9 source lines, 416 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/func-outside-1.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
