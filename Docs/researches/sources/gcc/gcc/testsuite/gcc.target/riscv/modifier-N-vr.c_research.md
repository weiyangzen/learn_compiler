# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/modifier-N-vr.c

## Purpose
This inline-assembly formatting test validates how RISC-V operand modifiers are rendered into assembler syntax. The file uses `check-function-bodies` or exact opcode text to ensure register-number substitution stays stable.

## Important APIs/Data Structures
The file exposes a very small code surface. pragmas: `#pragma riscv intrinsic "vector"`; inline assembly operands are part of the tested surface.

## Control Flow
Execution inside the function body is mostly delegated to inline assembly, so the compiler’s operand printing and validation rules are the real control-flow target.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -march=rv64gv -mabi=lp64 target guards: dg-skip-if: "" { *-*-* } { "-flto" } { "" } } */.

## Integration Points
The integration point is the inline-asm operand printer and validator in the RISC-V backend/frontend boundary. The final DejaGNU checks are the observable contract: { dg-final { check-function-bodies "**" "" } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "" { *-*-* } { "-flto" } { "" } } */. Key build options: dg-options: -march=rv64gv -mabi=lp64.
