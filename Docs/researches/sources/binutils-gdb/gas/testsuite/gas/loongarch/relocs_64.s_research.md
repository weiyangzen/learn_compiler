# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/relocs_64.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/relocs_64.s`
Purpose: 64-bit relocation-emission counterpart. Important symbols/config: adds `%abs64_*`, `%pc64_*`, `%got64_*`, `%ie64_*`, `%le64_*`, `%desc64_*`, `R_LARCH_ADD_CALL36`, and relaxed LD/GD/DESC `pcaddi` forms. Dependencies/integration: broad coverage of 64-bit relocation sequences and TLS/descriptor plumbing. Risks/study notes: this is likely the most complete single file for LA64 relocation study.
