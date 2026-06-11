# Research: sources/binutils-gdb/gas/testsuite/gas/s390/cfi-regnames.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/cfi-regnames.s`
Purpose: positive counterpart covering legal CFI register names on S/390. Symbols/config: four functions `gr`, `fpr`, `vr`, `ar`; each uses `.cfi_register` across the full valid register set and `.size` metadata. Dependencies/integration: validates name parsing for all architectural register classes. Risks/study: authoritative reference for accepted CFI symbolic regnames.
