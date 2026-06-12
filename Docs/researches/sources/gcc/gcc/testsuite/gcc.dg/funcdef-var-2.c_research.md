# Research: sources/gcc/gcc/testsuite/gcc.dg/funcdef-var-2.c

## Purpose
This file is a GCC testsuite input focused on function definition syntax constraints around attributes, storage classes, or stray declarators. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test ICE on defining function with a name previously declared as a nonfunction. Bug 28299 from Bernhard Fischer <aldot@gcc.gnu.org>. Reduced testcase from Volker Reichelt <reichelt@gcc.gnu.org>.`. The main executable surface is concentrated in foo rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-Wmissing-prototypes", dg-warning: "no previous prototype" "no previous prototype" { target *-*-*, dg-error: "redeclared as different kind of symbol", dg-message: "note: previous declaration" "previous declaration" { target *-*-*.

## Important APIs/Data Structures
- Function definitions under test: foo.
- File-scope state involved in the oracle: foo.

## Control Flow
Control enters the interesting path through foo. The file is largely straight-line, which is typical for reduced compiler regressions. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-Wmissing-prototypes", dg-warning: "no previous prototype" "no previous prototype" { target *-*-*, dg-error: "redeclared as different kind of symbol", dg-message: "note: previous declaration" "previous declaration" { target *-*-*.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. Target gating and option directives make backend capabilities, ABI properties, or system-header availability explicit prerequisites. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/funcdef-var-2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior.

## Test/Build Signals
Primary build/test signals: 11 source lines, 547 bytes, mode `compile`, and 5 captured directive categories. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/funcdef-var-2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
