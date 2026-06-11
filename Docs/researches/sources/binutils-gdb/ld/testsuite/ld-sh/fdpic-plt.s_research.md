# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-plt.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-plt.s`
Simple SH FDPIC PLT relocation test. Function `f` loads two literal-pool entries, `.L1` and `.L2`, containing `foo@PLT` and `bar@PLT`. Dependencies are linker generation of PLT entries for callable symbols. Risk/study: no calls occur here; the test isolates relocation/value production, not call execution.
