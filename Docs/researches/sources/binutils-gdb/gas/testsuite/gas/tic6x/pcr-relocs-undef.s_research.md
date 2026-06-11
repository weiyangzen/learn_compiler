# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/pcr-relocs-undef.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/pcr-relocs-undef.s`
Purpose: negative test for `$PCR_OFFSET` using undefined `S0`/`L1` targets. It emits one `mvk` after `.align 5`. Integration role is relocation-expression validation; risk is undefined-symbol handling for PCR relocations.
