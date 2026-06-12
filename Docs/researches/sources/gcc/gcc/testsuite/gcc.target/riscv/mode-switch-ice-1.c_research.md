# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/mode-switch-ice-1.c

## Purpose
This compile-only regression is aimed at compiler stability, not source-language correctness. It creates a struct-return path that used to trigger an internal compiler error during mode switching.

## Important APIs/Data Structures
The file exposes a very small code surface. structs: A, B.

## Control Flow
The source is intentionally minimal; control flow mainly exists so the compiler will enter the backend path named by the directive scans.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -O2.

## Integration Points
The integration point is whatever backend or preprocessor contract the final scan directives encode.

## Risks
The source intentionally leans on undefined C behavior (falling off a non-void function) because the target is compiler robustness, not language semantics; other diagnostics could mask the original ICE.

## Test/Build Signals
Execution mode: dg-do: compile. Key build options: dg-options: -O2.
