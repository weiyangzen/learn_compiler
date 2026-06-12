# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/modifier-H-error-1.c

## Purpose
This inline-assembly diagnostic test checks that GCC rejects an invalid operand modifier usage at compile time. The body is intentionally tiny so the pass/fail condition is the exact frontend/backend diagnostic rather than generated code behavior.

## Important APIs/Data Structures
The file exposes a very small code surface. inline assembly operands are part of the tested surface.

## Control Flow
Execution inside the function body is mostly delegated to inline assembly, so the compiler’s operand printing and validation rules are the real control-flow target.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile { target { rv32 options: dg-options: -march=rv32gc -mabi=ilp32d -O0 target guards: dg-skip-if: "" { *-*-* } { "-flto" } { "" } } */.

## Integration Points
The integration point is the inline-asm operand printer and validator in the RISC-V backend/frontend boundary. The final DejaGNU checks are the observable contract: { dg-error "modifier 'H' is for integer registers only" "" { target { "riscv*-*-*" } } 0 }

## Risks
Diagnostic wording is part of the contract here; changing the error text or the phase that emits it will require the test to move with the compiler.

## Test/Build Signals
Execution mode: dg-do: compile { target { rv32. Skip/guard signals: "" { *-*-* } { "-flto" } { "" } } */. Key build options: dg-options: -march=rv32gc -mabi=ilp32d -O0. Expected diagnostics: `modifier 'H' is for integer registers only`.
