# Research: sources/gcc/gcc/testsuite/c-c++-common/diagnostic-format-sarif-file-valid-CP850.c

## Purpose
This testcase exercises GCC's SARIF file emitter and uses harness scans to verify JSON shape, artifact metadata, result contents, or encoding edge cases. The source comment identifies the focus as: Adapted from gcc.dg/diagnostic-input-charset-1.c. DejaGnu runs it as a `compile` testcase, so the file itself is the complete unit under test rather than application code. Success is usually determined after compilation by scanning dumps, assembler, emitted side files, or generated diagnostics rather than by rich program output.

## Important APIs/Data Structures
There are no meaningful function bodies here; the observable API surface is the directive/declaration set itself. Harness control primitives present: `dg-do`, `dg-excess-errors`, `dg-final`, `dg-options`, `dg-require-iconv`.

## Control Flow
There is essentially no runtime control flow; translation and post-build inspection are the behavior under test. A second validation phase happens in `dg-final`, where the harness inspects dumps, assembler, generated files, or diagnostics to confirm the internal compiler pipeline followed the intended route.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. Compiler-option dependencies are explicit: `"-finput-charset=CP850 -fdiagnostics-format=sarif-file"`. The DejaGnu support procedures for dump scanning, assembler matching, SARIF-file verification, or Ada-spec cleanup are required harness dependencies.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. SARIF cases integrate directly with the diagnostic-emission subsystem by asserting on the generated `.sarif` side file rather than just terminal output.

## Risks
The main risk is semantic drift between the narrow testcase pattern and the compiler subsystem behavior it is meant to pin down.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flags under test: `"-finput-charset=CP850 -fdiagnostics-format=sarif-file"`. Post-build or post-run validation hooks: `scan-sarif-file`, `verify-sarif-file`.
