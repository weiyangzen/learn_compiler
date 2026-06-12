# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/mipsprefetch.c

## Purpose
This compile-only vendor-extension test checks how `__builtin_prefetch` maps to the MIPS-compatible prefetch operation exposed on this RISC-V target. It covers both encodable offsets and out-of-range cases that should degrade into `nop` rather than malformed instructions.

## Important APIs/Data Structures
The file exposes a very small code surface. builtins: `__builtin_prefetch`.

## Control Flow
The four wrappers differ only by offset/read-write arguments, making it easy to see whether the backend emits the prefetch form directly or substitutes a harmless `nop`.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -march=rv32imafd_xmipscbop -fpic; dg-options: -march=rv64imafd_xmipscbop -fpic -mabi=lp64d target guards: dg-skip-if: "" { *-*-* } { "-O0" "-Og" } } */.

## Integration Points
The integration point is vendor-extension instruction selection for `xmipscmov` or `xmipscbop`. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-times "mips.pref\t8,0\\(\[a-x0-9\]+\\)" 1 } }; { dg-final { scan-assembler-times "mips.pref\t8,3\\(\[a-x0-9\]+\\)" 1 } }; { dg-final { scan-assembler-times "nop" 2 } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "" { *-*-* } { "-O0" "-Og" } } */. Key build options: dg-options: -march=rv32imafd_xmipscbop -fpic; dg-options: -march=rv64imafd_xmipscbop -fpic -mabi=lp64d. Positive checks: scan-assembler-times "mips.pref\t8,0\\(\[a-x0-9\]+\\)" 1; scan-assembler-times "mips.pref\t8,3\\(\[a-x0-9\]+\\)" 1; scan-assembler-times "nop" 2.
