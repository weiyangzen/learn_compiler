# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/combined-directives-3.c

## Purpose
This OpenACC testcase checks directive parsing, lowering, classification, diagnostics, or runtime semantics for a focused construct or builtin. The source comment identifies the focus as: Verify the accuracy of the line number associated with combined constructs. The file is a self-contained testsuite input whose declarations, directives, and local assertions encode the entire scenario under test.

## Important APIs/Data Structures
Primary callable entry points or helpers: `main`. Compiler pragma interfaces under test: `#pragma acc parallel loop seq auto /* { dg-error "'seq' overrides other OpenACC loop specifiers" } */`, `#pragma acc loop`, `#pragma acc parallel loop gang auto /* { dg-error "'auto' conflicts with other OpenACC loop specifiers" } */`, `#pragma acc loop worker auto /* { dg-error "'auto' conflicts with other OpenACC loop specifiers" } */`, `#pragma acc loop vector`, `#pragma acc serial loop seq auto /* { dg-error "'seq' overrides other OpenACC loop specifiers" } */`, and 4 more. Harness control primitives present: `dg-error`.

## Control Flow
Runtime-oriented cases funnel through `main`, which sets up the inputs, executes the narrow scenario under test, and aborts or returns when an invariant fails. Explicit loop count in the source body: 10, which matters because loop form often drives optimizer, OpenACC, or debug-info behavior in these tests. Pragmas partition the apparent control flow into host code plus compiler-generated accelerator regions, so the important transitions happen during lowering and classification.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. OpenACC/OpenMP pragma cases additionally depend on the corresponding lowering passes and, for run tests, the accelerator runtime or host fallback path.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. OpenACC pragmas integrate with region classification, privatization analysis, kernel decomposition, and launch-dimension bookkeeping.

## Risks
The oracle includes diagnostic text, so wording churn or column shifts can break the test even when the underlying semantic behavior is unchanged. OpenACC lowering behavior is subtle; small classification or privatization changes can flip the expected dump output or diagnostics.

## Test/Build Signals
Expected diagnostics are part of the build signal, so the compiler must emit the annotated warnings or errors at the intended locations. Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
