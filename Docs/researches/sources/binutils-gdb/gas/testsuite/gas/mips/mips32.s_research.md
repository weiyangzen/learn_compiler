# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips32.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips32.s`
Baseline MIPS32 CPU corpus. Key coverage includes `clo/clz`, multiply-accumulate family, `pref`, `cache`, TLB ops, `wait`, `break`, and `sdbbp`, with `r6` guards documenting ISA-specific exclusions. Study note: the comments around `break` explain a historical semantic change in single-argument interpretation, making this file part regression test and part policy lock.
