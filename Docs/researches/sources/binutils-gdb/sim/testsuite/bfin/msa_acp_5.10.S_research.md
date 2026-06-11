# Research: sources/binutils-gdb/sim/testsuite/bfin/msa_acp_5.10.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/msa_acp_5.10.S`
- Purpose/integration: checks accumulator negate-after-shift corner cases and corresponding `ASTAT` overflow bits.
- Key mechanics: loads `A0`/`A1` with `0x8000<<8`, negates them, then validates `_AV0/_AV0S` and `_AV1/_AV1S` patterns with `checkreg`.
- Risks/study notes: good oracle for accumulator overflow-bit partitioning between `A0` and `A1`.
