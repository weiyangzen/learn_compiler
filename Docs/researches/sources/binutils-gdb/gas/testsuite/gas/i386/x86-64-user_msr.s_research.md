# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-user_msr.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-user_msr.s`
Positive counterpart for USER_MSR support, covering register-register and immediate-register forms in both AT&T and Intel syntax, with extended registers like `%r22` and `%r24`. `_start` plus `.intel_syntax noprefix` make this a clean parser/encoder matrix for the accepted operand orderings of `urdmsr` and `uwrmsr`. Risk: width/ordering confusion is the main failure mode, since the mnemonics are not widely familiar.
