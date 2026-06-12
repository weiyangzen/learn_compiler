# Research: sources/gcc/gcc/testsuite/gcc.dg/format/xopen-1.c

## Purpose
This file is a GCC testsuite input focused on X/Open and `strfmon` formatter validation. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test for X/Open format extensions, as found in the Single Unix Specification and in Austin Group draft 7.`. The main executable surface is concentrated in foo rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-std=gnu99 -Wformat", dg-warning: "precision" "precision with %C", "length" "bad %hC", "length" "bad %hhC", "length" "bad %lC", "length" "bad %llC", "length" "bad %jC", and 33 more.

## Important APIs/Data Structures
- Function definitions under test: foo.
- Declared entry points or external hooks: printf, scanf, vprintf, vscanf.
- `format.h` is a key support fixture that supplies typedefs, attribute spellings, and libc-like prototypes used by the format-warning tests.

## Control Flow
Control enters the interesting path through foo. The visible control constructs are 1 `if`, 2 `for`, 2 `case`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: "format.h".
- Library-facing calls in the body: printf, scanf, vprintf, vscanf.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-std=gnu99 -Wformat", dg-warning: "precision" "precision with %C", "length" "bad %hC", "length" "bad %hhC", "length" "bad %lC", "length" "bad %llC", "length" "bad %jC", and 33 more.
- The format tests depend on the local support header `format.h`, which defines attribute aliases and target-specific format families used across the directory.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/format/xopen-1.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior.

## Test/Build Signals
Primary build/test signals: 125 source lines, 7017 bytes, mode `compile`, and 3 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/format/xopen-1.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
