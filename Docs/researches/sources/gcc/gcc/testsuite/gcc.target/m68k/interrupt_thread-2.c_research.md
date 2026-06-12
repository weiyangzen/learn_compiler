# Research: sources/gcc/gcc/testsuite/gcc.target/m68k/interrupt_thread-2.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the m68k backend, checking interrupt-related attributes, diagnostics, or handler code generation.

## Important APIs/Data Structures
Macros: `IH`. Target-facing attributes or type annotations: `interrupt_handler, interrupt_handler`; `interrupt_handler, IH`; `IH, interrupt_handler`; `IH, IH`. Externally provided functions/symbols consumed here: `f1`, `f2`, `f3`, `f4`.

## Control Flow
Control flow is intentionally minimal and mostly straight-line; the value of the file comes from the target options and resulting emitted code rather than from complex source logic.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the m68k backend through target-specific options, attributes, or expected assembler patterns. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the test scenario.

## Risks
Interrupt tests are tightly coupled to backend attribute semantics and prologue/epilogue conventions.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-mcpu=fidoa"`. Diagnostic oracle: the file expects specific frontend/backend diagnostics at marked locations.
