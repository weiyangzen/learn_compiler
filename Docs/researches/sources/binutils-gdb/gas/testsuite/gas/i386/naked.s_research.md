# Research: sources/binutils-gdb/gas/testsuite/gas/i386/naked.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/naked.s`
Purpose: `noprefix` AT&T-syntax parser stress test with unusual segment overrides, expressions, address-size prefixes, and mixed old/new mnemonics. Important symbols/config: `.att_syntax noprefix`, label `foo`, `addr16 rclb`, MMX shift, `pushl $2`; integration role: ensures GAS can parse AT&T operands without `%`/`$` prefixes; risks/study notes: this is mostly about syntax mode rather than instruction legality.
