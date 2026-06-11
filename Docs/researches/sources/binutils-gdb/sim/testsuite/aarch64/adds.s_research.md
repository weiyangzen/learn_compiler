# Research: sources/binutils-gdb/sim/testsuite/aarch64/adds.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/adds.s`
Purpose: AArch64 simulator test for `adds`/`subs` flag behavior in 32-bit and 64-bit forms.

Important symbols/configuration:
- Uses `testutils.inc` harness with `start`, `pass`, `fail`.
- Exercises Z/N/C/V outcomes with carefully chosen operands, including min-int overflow cases.

Dependencies:
- Requires assembler support for immediates like `#0x80000000`/`#0x8000000000000000`.
- Depends on branch-on-condition correctness (`bne`, `bpl`, `bcc`, `bvc`, `bcs`).

Integration role:
- Regression test for integer ALU + condition flags in the AArch64 simulator/tests framework.

Risks:
- Assumes assembler accepts these literal forms directly.
- Only spot-checks representative cases, not exhaustive flag-state combinations.

Study notes:
- Comments explain the intended flag each operand pair is validating.
