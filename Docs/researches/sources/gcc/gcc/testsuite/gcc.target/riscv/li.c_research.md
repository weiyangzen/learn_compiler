# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/li.c

## Purpose
This run-time test validates the assembler/compiler handling of the `li` pseudoinstruction across a spread of 32-bit and 64-bit immediates. The executable aborts if any loaded constant differs from the expected literal.

## Important APIs/Data Structures
The file exposes a very small code surface. headers: `stdlib.h`; inline assembly operands are part of the tested surface.

## Control Flow
Preprocessor conditionals run first and act as hard gates: any unexpected macro configuration turns into an immediate compile/preprocess failure via `#error`. Execution inside the function body is mostly delegated to inline assembly, so the compiler’s operand printing and validation rules are the real control-flow target. `main` executes a sequence of constant-load checks and aborts on the first mismatch, turning every immediate literal into a direct runtime assertion.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: run headers: `stdlib.h`.

## Integration Points
The file integrates with the assembler `li` pseudo-expansion as observed through GCC inline assembly constraints and runtime verification.

## Risks
Runtime coverage is good for constant correctness, but the test only samples selected immediates and does not exhaust the full `li` space.

## Test/Build Signals
Execution mode: dg-do: run.
