# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_st_dr_h.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_st_dr_h.s`
Purpose: immediate-offset halfword-store regression. Important symbols/configuration: `W [Pn + const] = Rn`, zero-extending halfword readback, and `.ifndef BFIN_HOST` guards around `P3`/`SP` cases. Integration role: direct-address store coverage for halfword writes, including host-vs-simulator conditional behavior. Risks/study notes: host builds skip some address cases, so coverage differs by environment; like other halfword store tests, only the low 16 bits are validated.
