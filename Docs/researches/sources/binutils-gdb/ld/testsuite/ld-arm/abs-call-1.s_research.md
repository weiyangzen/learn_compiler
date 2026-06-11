# Research: sources/binutils-gdb/ld/testsuite/ld-arm/abs-call-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/abs-call-1.s`
ARM/Thumb absolute-branch fixture. It defines absolute symbol `foo = 0x100000` and emits ARM and Thumb `bl`, `b`, and `blx` to that address/value. Integration role is testing relocation or direct encoding of absolute call/jump targets across instruction sets. Risk/study: comment notes a GAS limitation for one Thumb form.
