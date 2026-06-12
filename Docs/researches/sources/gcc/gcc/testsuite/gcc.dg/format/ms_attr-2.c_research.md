# Research: sources/gcc/gcc/testsuite/gcc.dg/format/ms_attr-2.c

## Purpose
This file is a GCC testsuite input focused on Microsoft-flavored format specifiers, attributes, and warning policy on MinGW targets. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test for format attributes: test use of __attribute__.`. The main executable surface is concentrated in foo rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile { target { *-*-mingw*, dg-options: "-std=gnu99 -Wformat", dg-warning: "format" "attribute format printf", "format" "attribute format __printf__", "format" "attribute format scanf", "format" "attribute format __scanf__", "format" "attribute format strftime", "format" "attribute format __strftime__", and 12 more.

## Important APIs/Data Structures
- Function definitions under test: foo.
- Declared entry points or external hooks: tformatprintf, tformat__printf__, tformatscanf, tformat__scanf__, tformatstrftime, tformat__strftime__, and 10 more.
- Preprocessor helpers shaping the testcase: DONT_GNU_PROTOTYPE.
- GCC-specific attributes exercised directly: format(ms_printf, 1, 2, format(__ms_printf__, 1, 2, format(ms_scanf, 1, 2, format(__ms_scanf__, 1, 2, format(ms_strftime, 1, 0, format(__ms_strftime__, 1, 0, and 12 more.
- `format.h` is a key support fixture that supplies typedefs, attribute spellings, and libc-like prototypes used by the format-warning tests.

## Control Flow
Control enters the interesting path through foo. The visible control constructs are 1 `for`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: "format.h".
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile { target { *-*-mingw*, dg-options: "-std=gnu99 -Wformat", dg-warning: "format" "attribute format printf", "format" "attribute format __printf__", "format" "attribute format scanf", "format" "attribute format __scanf__", "format" "attribute format strftime", "format" "attribute format __strftime__", and 12 more.
- The format tests depend on the local support header `format.h`, which defines attribute aliases and target-specific format families used across the directory.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. Target gating and option directives make backend capabilities, ABI properties, or system-header availability explicit prerequisites. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/ms_attr-2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 68 source lines, 4141 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/ms_attr-2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
