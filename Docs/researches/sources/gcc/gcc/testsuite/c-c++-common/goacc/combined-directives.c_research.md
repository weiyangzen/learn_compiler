# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/combined-directives.c

## Purpose
This OpenACC testcase checks directive parsing, lowering, classification, diagnostics, or runtime semantics for a focused construct or builtin. The file is a self-contained testsuite input whose declarations, directives, and local assertions encode the entire scenario under test. Success is usually determined after compilation by scanning dumps, assembler, emitted side files, or generated diagnostics rather than by rich program output.

## Important APIs/Data Structures
Primary callable entry points or helpers: `test`. Compiler pragma interfaces under test: `#pragma acc parallel loop collapse (2)`, `#pragma acc parallel loop gang`, `#pragma acc parallel loop worker`, `#pragma acc parallel loop vector`, `#pragma acc parallel loop seq`, `#pragma acc parallel loop auto`, and 21 more. Harness control primitives present: `dg-additional-options`, `dg-final`.

## Control Flow
The file is organized around helper routine(s) such as `test`, with the testsuite harness treating successful compilation, dump matching, or runtime completion as the pass condition. Explicit loop count in the source body: 45, which matters because loop form often drives optimizer, OpenACC, or debug-info behavior in these tests. Pragmas partition the apparent control flow into host code plus compiler-generated accelerator regions, so the important transitions happen during lowering and classification. A second validation phase happens in `dg-final`, where the harness inspects dumps, assembler, generated files, or diagnostics to confirm the internal compiler pipeline followed the intended route.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. Compiler-option dependencies are explicit: `"-fdump-tree-gimple"`. The DejaGnu support procedures for dump scanning, assembler matching, SARIF-file verification, or Ada-spec cleanup are required harness dependencies. OpenACC/OpenMP pragma cases additionally depend on the corresponding lowering passes and, for run tests, the accelerator runtime or host fallback path.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. Tree-dump scans tie the testcase to specific middle-end passes and their textual dump formats, making this an integration check across parsing, lowering, and optimization. OpenACC pragmas integrate with region classification, privatization analysis, kernel decomposition, and launch-dimension bookkeeping.

## Risks
Pass-dump and assembler checks are brittle against internal renaming, optimization reshaping, or backend spelling differences. OpenACC lowering behavior is subtle; small classification or privatization changes can flip the expected dump output or diagnostics.

## Test/Build Signals
Compiler flags under test: `"-fdump-tree-gimple"`. Post-build or post-run validation hooks: `scan-tree-dump`, `scan-tree-dump-times`.
