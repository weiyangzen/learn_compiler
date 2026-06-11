# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0031.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0031.S`
- Purpose/integration: verifies that scalar 16-bit add/sub instructions set sticky `_VS` as well as `_V`.
- Key mechanics: performs many `+/- (NS)` and saturating halfword cases, checking that `VS` appears in the final `ASTAT` where appropriate.
- Risks/study notes: this file is explicitly about sticky-overflow behavior, not arithmetic correctness alone.
