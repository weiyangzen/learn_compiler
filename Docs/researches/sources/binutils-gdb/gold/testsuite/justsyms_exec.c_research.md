# Research: sources/binutils-gdb/gold/testsuite/justsyms_exec.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/justsyms_exec.c`
Purpose: executable-address test for `--just-symbols` against a linked image. Important symbols are external `exported_func` and `exported_data`, with `check()` validating expected absolute addresses; integration is to ensure text/data addresses are imported correctly, accounting for PowerPC64 ELFv1 descriptors. Risk/study: hardcoded addresses make this strictly harness-config dependent.
