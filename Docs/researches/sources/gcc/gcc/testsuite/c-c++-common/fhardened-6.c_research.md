# Research: sources/gcc/gcc/testsuite/c-c++-common/fhardened-6.c

## Purpose
This testcase validates `-fhardened` expansion into lower-level hardening options, macros, warnings, or emitted code on supported targets. DejaGnu runs it as a `compile { target *-*-linux* *-*-gnu*` testcase, so the file itself is the complete unit under test rather than application code. Success is usually determined after compilation by scanning dumps, assembler, emitted side files, or generated diagnostics rather than by rich program output.

## Important APIs/Data Structures
Primary callable entry points or helpers: `foo`. Harness control primitives present: `dg-do`, `dg-final`, `dg-options`, `dg-warning`.

## Control Flow
The file is organized around helper routine(s) such as `foo`, with the testsuite harness treating successful compilation, dump matching, or runtime completion as the pass condition. A second validation phase happens in `dg-final`, where the harness inspects dumps, assembler, generated files, or diagnostics to confirm the internal compiler pipeline followed the intended route.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. Compiler-option dependencies are explicit: `"-fhardened -O -ftrivial-auto-var-init=uninitialized -fdump-tree-gimple"`. The DejaGnu support procedures for dump scanning, assembler matching, SARIF-file verification, or Ada-spec cleanup are required harness dependencies.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. Tree-dump scans tie the testcase to specific middle-end passes and their textual dump formats, making this an integration check across parsing, lowering, and optimization.

## Risks
The oracle includes diagnostic text, so wording churn or column shifts can break the test even when the underlying semantic behavior is unchanged. Pass-dump and assembler checks are brittle against internal renaming, optimization reshaping, or backend spelling differences. Target-specific gating means failures may only appear on certain ABIs or backends, which raises reproduction cost.

## Test/Build Signals
Primary harness mode: `compile { target *-*-linux* *-*-gnu*`. Compiler flags under test: `"-fhardened -O -ftrivial-auto-var-init=uninitialized -fdump-tree-gimple"`. Post-build or post-run validation hooks: `scan-tree-dump`, `scan-tree-dump-not`. Expected diagnostics are part of the build signal, so the compiler must emit the annotated warnings or errors at the intended locations.
