# Research: sources/gcc/gcc/testsuite/gcc.dg/format/warn-signedness.c

## Purpose
This file is a GCC testsuite input focused on specialized format warnings for signedness, `long long`, or `%z` length modifiers. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `PR c/60194`. The main executable surface is concentrated in foo rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-Wformat -Wformat-signedness", dg-warning: "expects argument of type 'int', but argument 2 has type 'unsigned int'", "expects argument of type 'unsigned int', but argument 2 has type 'int'".

## Important APIs/Data Structures
- Function definitions under test: foo.
- Declared entry points or external hooks: __builtin_printf.
- Builtins referenced explicitly: __builtin_printf.

## Control Flow
Control enters the interesting path through foo. The file is largely straight-line, which is typical for reduced compiler regressions. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- GCC builtin dependencies: __builtin_printf.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-Wformat -Wformat-signedness", dg-warning: "expects argument of type 'int', but argument 2 has type 'unsigned int'", "expects argument of type 'unsigned int', but argument 2 has type 'int'".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/warn-signedness.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. Builtin-based tests are tightly coupled to GCC internals, so parser, folder, or expander changes can break the oracle even if ordinary user code still works.

## Test/Build Signals
Primary build/test signals: 11 source lines, 480 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/warn-signedness.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
