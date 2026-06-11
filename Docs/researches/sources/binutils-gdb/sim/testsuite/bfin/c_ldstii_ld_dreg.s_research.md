# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_ld_dreg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_ld_dreg.s`
Purpose: immediate-offset 32-bit load test for data registers. Important symbols: simple `[Pn + const]` full-word loads from seven bases, with repeated accesses to the same offsets to confirm stability. Integration role: direct-address baseline for dword loads in the Blackfin simulator testsuite. Risks/study notes: since loads are full-width and aligned, this does not probe subword packing or extension behavior.
