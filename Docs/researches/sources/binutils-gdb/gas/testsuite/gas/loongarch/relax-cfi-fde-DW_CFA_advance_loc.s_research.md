# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/relax-cfi-fde-DW_CFA_advance_loc.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/relax-cfi-fde-DW_CFA_advance_loc.s`
Purpose: ensures relaxable instruction sequences still produce correct FDE `DW_CFA_advance_loc` relocations. Important symbols/config: repeated `.cfi_def_cfa`/`.cfi_restore` around `la.*`, TLS desc/le/ie/gd forms, raw `%le_*_r` sequence, and `call36`. Dependencies/integration: ties macro relaxation to debug-frame address advances. Risks/study notes: this is a cross-cutting assembler+DWARF test, not just instruction coverage.
