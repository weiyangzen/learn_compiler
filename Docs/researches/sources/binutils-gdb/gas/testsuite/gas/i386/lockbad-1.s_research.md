# Research: sources/binutils-gdb/gas/testsuite/gas/i386/lockbad-1.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/lockbad-1.s`
Purpose: negative counterpart to `lock-1.s`, covering unlockable instructions, register-only targets, and invalid operand orders. Important symbols/config: label `foo`, AT&T and Intel duplicates; integration role: ensures `lock` is rejected unless the instruction and operand form permit it; risks/study notes: compare line-for-line with `lock-1.s` to see the intended legality boundary.
