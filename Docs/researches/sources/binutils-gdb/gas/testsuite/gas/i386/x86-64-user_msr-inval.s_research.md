# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-user_msr-inval.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-user_msr-inval.s`
Negative coverage for 64-bit USER_MSR instructions `urdmsr` and `uwrmsr`, using invalid immediates and illegal memory/immediate operand positions. `_start` is only a harness; the integration role is operand and immediate-range diagnostics for newly added user-MSR syntax. Study note: the file clarifies the intended operand ordering by breaking it in multiple ways.
