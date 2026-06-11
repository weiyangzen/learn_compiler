# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch-6.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch-6.s`
Purpose: tests absolute immediate branch operands and `addr32` prefix behavior for `call`, `je`, and `jmp`. Important configuration is paired 32-bit-sized and larger-than-32-bit literals under default and `addr32` modes. Integration role is validating relocation/immediate-width handling for branch expressions in 64-bit mode; risk/study note: meaning depends on expected-encoding or expected-error harness outside the file.
