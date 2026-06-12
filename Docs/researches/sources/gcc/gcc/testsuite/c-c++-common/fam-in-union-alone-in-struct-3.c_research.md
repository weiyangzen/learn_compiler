# Research: sources/gcc/gcc/testsuite/c-c++-common/fam-in-union-alone-in-struct-3.c

## Purpose
This testcase probes flexible-array-member extensions and diagnostics in unions or otherwise-empty structs, often combined with size/runtime assertions. The source comment identifies the focus as: testing the correct usage of flexible array members in unions and alone in structures. DejaGnu runs it as a `compile` testcase, so the file itself is the complete unit under test rather than application code.

## Important APIs/Data Structures
There are no meaningful function bodies here; the observable API surface is the directive/declaration set itself. Named aggregate tags referenced in the file: `union with_fam_1`, `union with_fam_2`, `union with_fam_3`, `struct only_fam`, `struct only_fam_2`. Harness control primitives present: `dg-do`, `dg-error`, `dg-options`.

## Control Flow
There is essentially no runtime control flow; translation and post-build inspection are the behavior under test.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. Compiler-option dependencies are explicit: `"-pedantic-errors"`.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations.

## Risks
The oracle includes diagnostic text, so wording churn or column shifts can break the test even when the underlying semantic behavior is unchanged. Target-specific gating means failures may only appear on certain ABIs or backends, which raises reproduction cost.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flags under test: `"-pedantic-errors"`. Expected diagnostics are part of the build signal, so the compiler must emit the annotated warnings or errors at the intended locations.
