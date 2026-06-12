# Research: sources/gcc/gcc/testsuite/gcc.dg/func-ptr-conv-2.c

## Purpose
This file is a GCC testsuite input focused on invalid conversions between function pointers and object pointers. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Conversions between function and object pointers are not permitted in any version of ISO C, even with casts, except for the special case of converting a null pointer constant to function pointer type. Likewise, comparisons between function and object pointers are not permitted. PR c/11234.`. The main executable surface is concentrated in g rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-pedantic", dg-warning: "12:pointer" "bad conversion", "6:pointer" "bad conversion", "8:pointer" "bad conversion", "10:pointer" "bad conversion", "11:pointer" "bad conversion", dg-error: "12:pointer" "bad conversion", "6:pointer" "bad conversion".

## Important APIs/Data Structures
- Function definitions under test: g.
- Declared entry points or external hooks: f, void.
- File-scope state involved in the oracle: v1, v2, v3, v4, v5, c1, and 5 more.

## Control Flow
Control enters the interesting path through g. The visible control constructs are 1 `for`, 1 `case`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-pedantic", dg-warning: "12:pointer" "bad conversion", "6:pointer" "bad conversion", "8:pointer" "bad conversion", "10:pointer" "bad conversion", "11:pointer" "bad conversion", dg-error: "12:pointer" "bad conversion", "6:pointer" "bad conversion".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/func-ptr-conv-2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior.

## Test/Build Signals
Primary build/test signals: 56 source lines, 2263 bytes, mode `compile`, and 4 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/func-ptr-conv-2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
