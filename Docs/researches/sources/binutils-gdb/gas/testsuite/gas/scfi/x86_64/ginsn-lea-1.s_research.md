# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-lea-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-lea-1.s`
Purpose: x86-64 ginsn translation coverage for `lea` addressing variants. Symbols/config: `foo`; symbolic, immediate-like, RIP-relative, scaled index, and `.allow_index_reg` cases using `%riz`. Dependencies/integration: translator must understand which `lea` forms behave like register moves/address calcs relevant to CFA. Risks/study: useful for x86 address-form normalization.
