# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/variant_cc-2.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/variant_cc-2.s`
Purpose: counterpart to `variant_cc-1.s` where most `cc_*`/`nocc_*` globals are only declared, not defined, and only local `cc_local2`/`nocc_local2` plus their IFUNC forms exist. Integration role: separates undefined/global-symbol handling from local definition handling under `.variant_cc`. Risk: comments removing `.type` and label definitions are the test; any inference beyond that would be unsafe.
