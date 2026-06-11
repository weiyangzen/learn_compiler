# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch-3.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch-3.s`
Purpose: extends branch prefix coverage to `xbegin`, `lcallq`, and `ljmpq`. Important details are `data16` and `rex.w` variants applied to transactional and far-control-transfer instructions. Integration role is verifying less common 64-bit branch/far-jump encodings in GAS; risk/study note: absence of Intel-syntax counterparts suggests this file is narrowly about opcode/prefix legality.
