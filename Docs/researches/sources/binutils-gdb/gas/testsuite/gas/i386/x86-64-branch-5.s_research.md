# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch-5.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch-5.s`
Purpose: covers far call/jump and segment-load instructions in 64-bit mode. Important mnemonics are `lcallq`, `ljmpq`, `lfs[q]`, `lgs[q]`, and `lss[q]`, with Intel syntax using `TBYTE PTR`. Integration role is checking unusual memory-only control-transfer/segment forms; risk/study note: compact but ABI-relevant because these encodings are rare and easy to mishandle.
