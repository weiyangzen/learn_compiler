# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/memcpy-nonoverlapping.c

## Purpose
This compile-only code-generation test stresses constant-size `__builtin_memcpy` expansion for aligned, non-overlapping buffers. Each helper function chooses a size that should map to a predictable mix of loads and stores.

## Important APIs/Data Structures
The file exposes a very small code surface. builtins: `__builtin_assume_aligned`, `__builtin_memcpy`.

## Control Flow
Each helper function is straight-line code. The meaningful control flow lives in the compiler expansion path, where constant sizes choose by-pieces emission or the larger block-move/set fallback.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -mcpu=sifive-u74 -march=rv64gc -mabi=lp64 target guards: dg-skip-if: "" { *-*-* } { "-O0" "-Os" "-Oz" "-Og" } } */.

## Integration Points
These tests integrate with the constant-size block move/set expanders and with the target cost model that decides whether by-pieces emission is still allowed. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-times "ld\t" 17 } }; { dg-final { scan-assembler-times "sd\t" 17 } }; { dg-final { scan-assembler-times "lw\t" 6 } }; { dg-final { scan-assembler-times "sw\t" 6 } }; ...

## Risks
Exact instruction counts depend on size thresholds and cost-model heuristics, so backend tuning changes can invalidate the current totals.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "" { *-*-* } { "-O0" "-Os" "-Oz" "-Og" } } */. Key build options: dg-options: -mcpu=sifive-u74 -march=rv64gc -mabi=lp64. Positive checks: scan-assembler-times "ld\t" 17; scan-assembler-times "sd\t" 17; scan-assembler-times "lw\t" 6; scan-assembler-times "sw\t" 6; scan-assembler-times "lhu\t" 7; scan-assembler-times "sh\t" 7; ....
