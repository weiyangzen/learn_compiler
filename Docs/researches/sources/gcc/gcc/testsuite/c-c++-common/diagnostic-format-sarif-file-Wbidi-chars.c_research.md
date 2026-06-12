# Research: sources/gcc/gcc/testsuite/c-c++-common/diagnostic-format-sarif-file-Wbidi-chars.c

## Purpose
This testcase exercises GCC's SARIF file emitter and uses harness scans to verify JSON shape, artifact metadata, result contents, or encoding edge cases. The source comment identifies the focus as: Adapted from Wbidi-chars-1.c. DejaGnu runs it as a `compile` testcase, so the file itself is the complete unit under test rather than application code. Success is usually determined after compilation by scanning dumps, assembler, emitted side files, or generated diagnostics rather than by rich program output.

## Important APIs/Data Structures
Primary callable entry points or helpers: `main`. GCC-specific builtin hooks used directly: `__builtin_printf`. Harness control primitives present: `dg-do`, `dg-final`, `dg-options`.

## Control Flow
Runtime-oriented cases funnel through `main`, which sets up the inputs, executes the narrow scenario under test, and aborts or returns when an invariant fails. A second validation phase happens in `dg-final`, where the harness inspects dumps, assembler, generated files, or diagnostics to confirm the internal compiler pipeline followed the intended route.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. Compiler-option dependencies are explicit: `"-fdiagnostics-format=sarif-file"`. Builtin usage makes GCC front-end parsing and expansion semantics part of the dependency surface, not just libc behavior. The DejaGnu support procedures for dump scanning, assembler matching, SARIF-file verification, or Ada-spec cleanup are required harness dependencies.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. SARIF cases integrate directly with the diagnostic-emission subsystem by asserting on the generated `.sarif` side file rather than just terminal output.

## Risks
The main risk is semantic drift between the narrow testcase pattern and the compiler subsystem behavior it is meant to pin down.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flags under test: `"-fdiagnostics-format=sarif-file"`. Post-build or post-run validation hooks: `scan-sarif-file`, `verify-sarif-file`. Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
