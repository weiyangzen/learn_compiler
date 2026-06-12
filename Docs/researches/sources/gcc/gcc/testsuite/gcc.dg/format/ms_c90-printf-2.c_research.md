# Research: sources/gcc/gcc/testsuite/gcc.dg/format/ms_c90-printf-2.c

## Purpose
This file is a GCC testsuite input focused on Microsoft-flavored format specifiers, attributes, and warning policy on MinGW targets. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test for printf formats. Formats using C99 features should be rejected outside of C99 mode.`. The main executable surface is concentrated in foo rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile { target { *-*-mingw*, dg-options: "-std=iso9899:1990 -pedantic -Wformat", dg-warning: "unknown|format" "%hh is unsupported", "length|C" "%I64 in C90", "unknown|format" "%j is unsupported", "unknown|format" "%z is unsupported", "unknown|format" "%t is unsupported", "unknown|format" "%F is unsupported", and 2 more.

## Important APIs/Data Structures
- Function definitions under test: foo.
- Declared entry points or external hooks: printf.
- Preprocessor helpers shaping the testcase: USE_SYSTEM_FORMATS.
- `format.h` is a key support fixture that supplies typedefs, attribute spellings, and libc-like prototypes used by the format-warning tests.

## Control Flow
Control enters the interesting path through foo. The visible control constructs are 1 `for`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: "format.h".
- Library-facing calls in the body: printf.
- Harness-side dependencies encoded in directives: dg-do: compile { target { *-*-mingw*, dg-options: "-std=iso9899:1990 -pedantic -Wformat", dg-warning: "unknown|format" "%hh is unsupported", "length|C" "%I64 in C90", "unknown|format" "%j is unsupported", "unknown|format" "%z is unsupported", "unknown|format" "%t is unsupported", "unknown|format" "%F is unsupported", and 2 more.
- The format tests depend on the local support header `format.h`, which defines attribute aliases and target-specific format families used across the directory.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. Target gating and option directives make backend capabilities, ABI properties, or system-header availability explicit prerequisites. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/ms_c90-printf-2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior.

## Test/Build Signals
Primary build/test signals: 25 source lines, 1144 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/ms_c90-printf-2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
