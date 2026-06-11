# Research: sources/binutils-gdb/gas/testsuite/gas/i386/nop-3.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/nop-3.s`
Purpose: `.nops` with computed negative expression and explicit max size `7`, tied to `.altinstr_replacement` section sizing. Important symbols/config: local labels `140`-`144`, `.pushsection .altinstr_replacement`; integration role: regression test for expression evaluation inside `.nops`; risks/study notes: this file is about arithmetic robustness, not just padding bytes.
