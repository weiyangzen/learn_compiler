# Research: sources/gcc/gcc/testsuite/gcc.dg/format/ms_multattr-2.c

## Purpose
This file is a GCC testsuite input focused on Microsoft-flavored format specifiers, attributes, and warning policy on MinGW targets. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test for multiple format attributes. Test for printf and scanf attributes together, in different places on the declarations.`. The main executable surface is concentrated in foo rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile { target { *-*-mingw*, dg-options: "-std=gnu99 -Wformat", dg-warning: "format" "printf", "format" "scanf".

## Important APIs/Data Structures
- Function definitions under test: foo.
- Declared entry points or external hooks: my_vprintf_scanf, void, my_vprintf_scanf2, my_vprintf_scanf3.
- Preprocessor helpers shaping the testcase: USE_SYSTEM_FORMATS.
- GCC-specific attributes exercised directly: __format__(__ms_printf__, 1, 0, __format__(__ms_scanf__, 3, 4.
- `format.h` is a key support fixture that supplies typedefs, attribute spellings, and libc-like prototypes used by the format-warning tests.

## Control Flow
Control enters the interesting path through foo. The visible control constructs are 3 `for`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: "format.h".
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile { target { *-*-mingw*, dg-options: "-std=gnu99 -Wformat", dg-warning: "format" "printf", "format" "scanf".
- The format tests depend on the local support header `format.h`, which defines attribute aliases and target-specific format families used across the directory.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. Target gating and option directives make backend capabilities, ABI properties, or system-header availability explicit prerequisites. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/ms_multattr-2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 40 source lines, 1788 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/ms_multattr-2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
