# Research: sources/binutils-gdb/gas/testsuite/gas/i386/rdpid.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/rdpid.s`
Exercises `rdpid` in 32-bit text and again under `.code16`; `_start` is the only label; depends on mode-sensitive encoding and operand-size validation; integration role is ensuring the same mnemonic survives mode switches; risk is mismatched operand width when assembling in 16-bit mode.
