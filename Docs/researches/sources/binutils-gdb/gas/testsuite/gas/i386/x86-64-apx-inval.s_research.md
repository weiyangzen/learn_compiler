# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-inval.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-inval.s`
Negative APX_F file targeting illegal NF usage, forbidden prefix combinations, invalid APX forms of legacy ops, and EVEX/high-byte-register conflicts (`%ah`); role is semantic validation of APX-specific prefixes and operand rules; risk is prefix-combination logic becoming inconsistent.
