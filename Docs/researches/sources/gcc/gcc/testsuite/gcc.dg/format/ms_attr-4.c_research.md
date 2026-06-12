# Research: sources/gcc/gcc/testsuite/gcc.dg/format/ms_attr-4.c

## Purpose
This file is a GCC testsuite input focused on Microsoft-flavored format specifiers, attributes, and warning policy on MinGW targets. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test for format attributes: test use of __attribute__ in prefix attributes.`. The main executable surface is concentrated in baz rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile { target { *-*-mingw*, dg-options: "-std=gnu99 -Wformat", dg-warning: "format" "attribute format printf case 0", "format" "attribute format printf case 1", "format" "attribute format printf case 2", "format" "attribute format printf case 3".

## Important APIs/Data Structures
- Function definitions under test: baz.
- Declared entry points or external hooks: tformatprintf0, tformatprintf1, foo, bar, tformatprintf2, tformatprintf3.
- Preprocessor helpers shaping the testcase: USE_SYSTEM_FORMATS.
- GCC-specific attributes exercised directly: format(ms_printf, 1, 2, noreturn.
- `format.h` is a key support fixture that supplies typedefs, attribute spellings, and libc-like prototypes used by the format-warning tests.

## Control Flow
Control enters the interesting path through baz. The visible control constructs are 1 `for`, 4 `case`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: "format.h".
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile { target { *-*-mingw*, dg-options: "-std=gnu99 -Wformat", dg-warning: "format" "attribute format printf case 0", "format" "attribute format printf case 1", "format" "attribute format printf case 2", "format" "attribute format printf case 3".
- The format tests depend on the local support header `format.h`, which defines attribute aliases and target-specific format families used across the directory.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. Target gating and option directives make backend capabilities, ABI properties, or system-header availability explicit prerequisites. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/ms_attr-4.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 26 source lines, 1180 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/ms_attr-4.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
