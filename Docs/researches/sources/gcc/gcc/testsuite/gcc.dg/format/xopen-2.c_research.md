# Research: sources/gcc/gcc/testsuite/gcc.dg/format/xopen-2.c

## Purpose
This file is a GCC testsuite input focused on X/Open and `strfmon` formatter validation. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test for X/Open format extensions, as found in the Single Unix Specification. Test for bug reported by Pierre-Canalsat PETIT <pierrecanalsat.petit.canalsat@canal-plus.com> in PR c/6547. The test for absence of a parameter for a width was done too early in the case of operand numbers and vprintf formats.`. The main executable surface is concentrated in foo rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-std=gnu99 -Wformat".

## Important APIs/Data Structures
- Function definitions under test: foo.
- Declared entry points or external hooks: vbar, printf.
- GCC-specific attributes exercised directly: __format__(__printf__, 2, 0.
- `format.h` is a key support fixture that supplies typedefs, attribute spellings, and libc-like prototypes used by the format-warning tests.

## Control Flow
Control enters the interesting path through foo. The visible control constructs are 4 `for`, 1 `case`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: "format.h".
- Library-facing calls in the body: printf.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-std=gnu99 -Wformat".
- The format tests depend on the local support header `format.h`, which defines attribute aliases and target-specific format families used across the directory.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/xopen-2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 21 source lines, 771 bytes, mode `compile`, and 2 captured directive categories. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/xopen-2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
