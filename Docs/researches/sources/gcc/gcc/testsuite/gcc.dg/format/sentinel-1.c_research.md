# Research: sources/gcc/gcc/testsuite/gcc.dg/format/sentinel-1.c

## Purpose
This file is a GCC testsuite input focused on `__sentinel__` attribute diagnostics on variadic APIs. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test for attribute sentinel.`. The main executable surface is concentrated in bar rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-std=gnu17 -Wformat", dg-warning: "applies to function types" "sentinel", "named arguments" "sentinel", "variadic functions" "sentinel", "not an integer constant" "sentinel", "less than zero" "sentinel", "not enough" "sentinel", and 1 more, dg-error: "wrong number of arguments" "sentinel", "not enough|too few arguments" "sentinel", dg-message: "note: declared here".

## Important APIs/Data Structures
- Function definitions under test: bar.
- Declared entry points or external hooks: execl, execlp, execle, foo5, foo6, foo7, and 4 more.
- Preprocessor helpers shaping the testcase: ATTR.
- File-scope state involved in the oracle: envp, ATTR.
- GCC-specific attributes exercised directly: __sentinel__, __sentinel__(1, __sentinel__(5, __sentinel__(0, __sentinel__("a", __sentinel__(-1, and 1 more.

## Control Flow
Control enters the interesting path through bar. The visible control constructs are 1 `for`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: <stddef.h>.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-std=gnu17 -Wformat", dg-warning: "applies to function types" "sentinel", "named arguments" "sentinel", "variadic functions" "sentinel", "not an integer constant" "sentinel", "less than zero" "sentinel", "not enough" "sentinel", and 1 more, dg-error: "wrong number of arguments" "sentinel", "not enough|too few arguments" "sentinel", dg-message: "note: declared here".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/sentinel-1.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 73 source lines, 3881 bytes, mode `compile`, and 5 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/sentinel-1.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
