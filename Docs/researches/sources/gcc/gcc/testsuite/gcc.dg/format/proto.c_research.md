# Research: sources/gcc/gcc/testsuite/gcc.dg/format/proto.c

## Purpose
This file is a GCC testsuite input focused on a reduced regression reproducer for a specific GCC format-warning bug. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The main executable surface is concentrated in test_print, test_pfprint rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-std=gnu17 -Wall", dg-warning: "'format' attribute can only be applied to variadic functions", "\\\[-Wattributes", "\\\[-Wformat", dg-error: "conflicting types".

## Important APIs/Data Structures
- Function definitions under test: test_print, test_pfprint.
- Declared entry points or external hooks: FMT, print2, print4, print5, print6, print7, and 9 more.
- Preprocessor helpers shaping the testcase: FMT.
- GCC-specific attributes exercised directly: __format__(__printf__, n1, n2.

## Control Flow
Control enters the interesting path through test_print, test_pfprint. The file is largely straight-line, which is typical for reduced compiler regressions. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-std=gnu17 -Wall", dg-warning: "'format' attribute can only be applied to variadic functions", "\\\[-Wattributes", "\\\[-Wformat", dg-error: "conflicting types".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/proto.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 89 source lines, 2777 bytes, mode `compile`, and 4 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/proto.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
