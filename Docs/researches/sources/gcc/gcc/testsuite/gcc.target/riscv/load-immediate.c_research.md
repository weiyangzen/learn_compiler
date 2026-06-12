# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/load-immediate.c

## Purpose
This compile-only optimization test checks that GCC does not emit redundant `li` instructions when storing small constants of different widths. The success condition is an exact instruction count, not program execution.

## Important APIs/Data Structures
The file exposes a very small code surface. functions: `sub1`, `sub2`, `sub3`, `sub4`.

## Control Flow
The source is intentionally minimal; control flow mainly exists so the compiler will enter the backend path named by the directive scans.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -march=rv64gc -mabi=lp64d target guards: dg-skip-if: "" { *-*-* } { "-O0" } } */.

## Integration Points
The file integrates with immediate materialization and store lowering decisions across integer widths. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-times "\tli\t" 4 } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "" { *-*-* } { "-O0" } } */. Key build options: dg-options: -march=rv64gc -mabi=lp64d. Positive checks: scan-assembler-times "\tli\t" 4.
