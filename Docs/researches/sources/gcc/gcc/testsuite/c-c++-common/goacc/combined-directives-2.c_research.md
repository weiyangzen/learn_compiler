# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/combined-directives-2.c

## Purpose
This OpenACC testcase checks directive parsing, lowering, classification, diagnostics, or runtime semantics for a focused construct or builtin. The source comment identifies the focus as: Ensure that bogus clauses aren't propagated in combined loop constructs. The file is a self-contained testsuite input whose declarations, directives, and local assertions encode the entire scenario under test.

## Important APIs/Data Structures
Primary callable entry points or helpers: `main`. Compiler pragma interfaces under test: `#pragma acc parallel loop vector copy(a[0:100]) reduction(+:a) /* { dg-error "'a' does not have pointer or array type" } */`, `#pragma acc serial loop vector copy(a[0:100]) reduction(+:a) /* { dg-error "'a' does not have pointer or array type" } */`. Harness control primitives present: `dg-error`.

## Control Flow
Runtime-oriented cases funnel through `main`, which sets up the inputs, executes the narrow scenario under test, and aborts or returns when an invariant fails. Explicit loop count in the source body: 2, which matters because loop form often drives optimizer, OpenACC, or debug-info behavior in these tests. Pragmas partition the apparent control flow into host code plus compiler-generated accelerator regions, so the important transitions happen during lowering and classification.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. OpenACC/OpenMP pragma cases additionally depend on the corresponding lowering passes and, for run tests, the accelerator runtime or host fallback path.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. OpenACC pragmas integrate with region classification, privatization analysis, kernel decomposition, and launch-dimension bookkeeping.

## Risks
The oracle includes diagnostic text, so wording churn or column shifts can break the test even when the underlying semantic behavior is unchanged. OpenACC lowering behavior is subtle; small classification or privatization changes can flip the expected dump output or diagnostics.

## Test/Build Signals
Expected diagnostics are part of the build signal, so the compiler must emit the annotated warnings or errors at the intended locations.
