# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/classify-kernels-unparallelized.c

## Purpose
This OpenACC testcase checks directive parsing, lowering, classification, diagnostics, or runtime semantics for a focused construct or builtin. The source comment identifies the focus as: Check offloaded function's attributes and classification for unparallelized OpenACC kernels. The file is a self-contained testsuite input whose declarations, directives, and local assertions encode the entire scenario under test. Success is usually determined after compilation by scanning dumps, assembler, emitted side files, or generated diagnostics rather than by rich program output.

## Important APIs/Data Structures
Primary callable entry points or helpers: `KERNELS`. Compiler pragma interfaces under test: `#pragma acc kernels copyin (a[0:N], b[0:N]) copyout (c[0:N]) /* { dg-line l_compute1 } */`. Local preprocessor definitions shape the test behavior: `N`. Harness control primitives present: `dg-additional-options`, `dg-final`, `dg-line`, `dg-note`, `dg-optimized`, `dg-prune-output`.

## Control Flow
The file is organized around helper routine(s) such as `KERNELS`, with the testsuite harness treating successful compilation, dump matching, or runtime completion as the pass condition. Explicit loop count in the source body: 1, which matters because loop form often drives optimizer, OpenACC, or debug-info behavior in these tests. Pragmas partition the apparent control flow into host code plus compiler-generated accelerator regions, so the important transitions happen during lowering and classification. A second validation phase happens in `dg-final`, where the harness inspects dumps, assembler, generated files, or diagnostics to confirm the internal compiler pipeline followed the intended route.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. Compiler-option dependencies are explicit: `"--param openacc-kernels=decompose"`, `"-O2"`, `"-fopt-info-all-omp"`, `"-fdump-tree-ompexp"`, `"-fdump-tree-parloops1-all"`, `"-fdump-tree-oaccloops"`, `"--param=openacc-privatization=noisy"`, `"-Wopenacc-parallelism"`. The DejaGnu support procedures for dump scanning, assembler matching, SARIF-file verification, or Ada-spec cleanup are required harness dependencies. OpenACC/OpenMP pragma cases additionally depend on the corresponding lowering passes and, for run tests, the accelerator runtime or host fallback path.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. Tree-dump scans tie the testcase to specific middle-end passes and their textual dump formats, making this an integration check across parsing, lowering, and optimization. OpenACC pragmas integrate with region classification, privatization analysis, kernel decomposition, and launch-dimension bookkeeping.

## Risks
It is sensitive to source layout because caret positions, line numbers, or SARIF regions are part of the expected output. Pass-dump and assembler checks are brittle against internal renaming, optimization reshaping, or backend spelling differences. Target-specific gating means failures may only appear on certain ABIs or backends, which raises reproduction cost. OpenACC lowering behavior is subtle; small classification or privatization changes can flip the expected dump output or diagnostics.

## Test/Build Signals
Compiler flags under test: `"--param openacc-kernels=decompose"`, `"-O2"`, `"-fopt-info-all-omp"`, `"-fdump-tree-ompexp"`, `"-fdump-tree-parloops1-all"`, `"-fdump-tree-oaccloops"`, `"--param=openacc-privatization=noisy"`, `"-Wopenacc-parallelism"`. Post-build or post-run validation hooks: `scan-tree-dump`, `scan-tree-dump-times`, `scan-tree-dump-not`.
