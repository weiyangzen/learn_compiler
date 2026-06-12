# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/ior-synthesis-1.c

## Purpose
This compile-only test checks that a 64-bit OR-with-constant expression is synthesized with the expected bit-manipulation immediates rather than a less efficient generic sequence.

## Important APIs/Data Structures
The file exposes a very small code surface. the test relies mainly on one small helper function plus DejaGNU directives.

## Control Flow
The source is intentionally minimal; control flow mainly exists so the compiler will enter the backend path named by the directive scans.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile { target { rv64 options: dg-options: -march=rv64gb -mabi=lp64d.

## Integration Points
The integration point is whatever backend or preprocessor contract the final scan directives encode. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-times "\\srori\t" 2 } }; { dg-final { scan-assembler-times "\\sori\t" 1 } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code.

## Test/Build Signals
Execution mode: dg-do: compile { target { rv64. Key build options: dg-options: -march=rv64gb -mabi=lp64d. Positive checks: scan-assembler-times "\\srori\t" 2; scan-assembler-times "\\sori\t" 1.
