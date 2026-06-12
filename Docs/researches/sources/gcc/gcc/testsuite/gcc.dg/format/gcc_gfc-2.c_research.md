# Research: sources/gcc/gcc/testsuite/gcc.dg/format/gcc_gfc-2.c

## Purpose
This file is a GCC testsuite input focused on Fortran-style `__gcc_gfc__` format attribute checking. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `PR c/35436`. The main executable surface is concentrated in bar rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-Wformat", dg-warning: "format", dg-error: "array of void", "locus".

## Important APIs/Data Structures
- Function definitions under test: bar.
- Declared entry points or external hooks: foo.
- GCC-specific attributes exercised directly: __format__(__gcc_gfc__, 1, 2.

## Control Flow
Control enters the interesting path through bar. The file is largely straight-line, which is typical for reduced compiler regressions. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-Wformat", dg-warning: "format", dg-error: "array of void", "locus".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/gcc_gfc-2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 13 source lines, 300 bytes, mode `compile`, and 4 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/gcc_gfc-2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
