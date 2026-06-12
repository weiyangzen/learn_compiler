# Research: sources/gcc/gcc/testsuite/gcc.target/mips/interrupt_handler.c

## Purpose
Acts as a backend code-generation/assembly test for the MIPS backend, checking interrupt-related attributes, diagnostics, or prologue/epilogue generation.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `interrupt`; `interrupt, use_shadow_register_set`; `interrupt, keep_interrupts_masked`; `interrupt, use_debug_exception_return`; `interrupt, use_shadow_register_set, keep_interrupts_masked`; `interrupt, use_shadow_register_set, use_debug_exception_return`. Defined functions: `f`, `__attribute__`. Externally provided functions/symbols consumed here: `t`.

## Control Flow
Control is split across a small helper set: `f`, `__attribute__`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
Interrupt tests are tightly coupled to backend attribute semantics and prologue/epilogue conventions.

## Test/Build Signals
Execution mode: `dg-do assemble`. Option surface: `dg-options "-mips32r2 -msoft-float"`.
