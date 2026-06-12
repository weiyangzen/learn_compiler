# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/mipscondmov.c

## Purpose
This compile-only vendor-extension test exercises ternary expressions across many integer types and predicates. Its purpose is to prove that the `xmipscmov` extension lowers those selects to `mips.ccmov` rather than branches or generic sequences.

## Important APIs/Data Structures
The file exposes a very small code surface. the test relies mainly on one small helper function plus DejaGNU directives.

## Control Flow
The source is intentionally minimal; control flow mainly exists so the compiler will enter the backend path named by the directive scans.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -march=rv32imafd_xmipscmov; dg-options: -march=rv64imafd_xmipscmov -mabi=lp64d target guards: dg-skip-if: "" { *-*-* } { "-O0" "-Og" } } */.

## Integration Points
The integration point is vendor-extension instruction selection for `xmipscmov` or `xmipscbop`. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-times "mips.ccmov" 96 } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "" { *-*-* } { "-O0" "-Og" } } */. Key build options: dg-options: -march=rv32imafd_xmipscmov; dg-options: -march=rv64imafd_xmipscmov -mabi=lp64d. Positive checks: scan-assembler-times "mips.ccmov" 96.
