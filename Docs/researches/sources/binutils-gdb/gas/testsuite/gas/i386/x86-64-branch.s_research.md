# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch.s`
Purpose: general 64-bit branch syntax test spanning indirect `call`/`jmp`, immediate branches, prefix-forced encodings via `.byte 0x66`, `retw`, and prediction hints `jz,pt` / `jz,pn`. Important details are the mix of `%rax` and `%ax` targets plus AT&T/Intel parity. Integration role is a broad sanity test for branch/control-transfer parsing; risk/study note: because it mixes many cases, it is a good survey file but not a focused minimal reproducer.
