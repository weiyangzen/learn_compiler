# Research: sources/gcc/gcc/testsuite/gcc.dg/gnu-compoundlit-1.c

## Purpose
This file is a GCC testsuite input focused on GNU compound literal semantics beyond strict ISO modes. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The main executable surface is concentrated in f, g, h, i rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-std=gnu23", dg-error: "empty initializer", "storage size", "register", "_Thread_local".

## Important APIs/Data Structures
- Function definitions under test: f, g, h, i.
- Declared entry points or external hooks: g.

## Control Flow
Control enters the interesting path through f, g, h, i. The visible control constructs are 1 `return`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-std=gnu23", dg-error: "empty initializer", "storage size", "register", "_Thread_local".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/gnu-compoundlit-1.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior.

## Test/Build Signals
Primary build/test signals: 26 source lines, 616 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/gnu-compoundlit-1.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
