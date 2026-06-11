# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_ld_dr_xh.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_ld_dr_xh.s`
Purpose: sign-extending immediate-offset halfword-load regression. Important symbols: the structure mirrors `c_ldstii_ld_dr_h.s`, but expected values flip to `0xFFFF....` where high bit 15 is set. Integration role: verifies extension semantics for the immediate-addressing form specifically. Risks/study notes: positive halfwords remain indistinguishable from zero-extension, so the negative checks are the real signal.
