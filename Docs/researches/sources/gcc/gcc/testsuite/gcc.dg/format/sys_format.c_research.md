# Research: sources/gcc/gcc/testsuite/gcc.dg/format/sys_format.c

## Purpose
This file is a GCC testsuite input focused on system-default formatter mappings and `%I32`/`%I64` style acceptance. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test system default printf formatter specifiers.`. The main executable surface is concentrated in bar rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile { target { *-*-mingw*, dg-options: "-std=gnu89".

## Important APIs/Data Structures
- Function definitions under test: bar.
- Declared entry points or external hooks: foo.
- Preprocessor helpers shaping the testcase: USE_SYSTEM_FORMATS.
- GCC-specific attributes exercised directly: format(printf, 1, 2.
- `format.h` is a key support fixture that supplies typedefs, attribute spellings, and libc-like prototypes used by the format-warning tests.

## Control Flow
Control enters the interesting path through bar. The file is largely straight-line, which is typical for reduced compiler regressions. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: "format.h".
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile { target { *-*-mingw*, dg-options: "-std=gnu89".
- The format tests depend on the local support header `format.h`, which defines attribute aliases and target-specific format families used across the directory.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. Target gating and option directives make backend capabilities, ABI properties, or system-header availability explicit prerequisites. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/sys_format.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 14 source lines, 401 bytes, mode `compile`, and 2 captured directive categories. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/sys_format.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
