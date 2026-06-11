# Research: sources/binutils-gdb/ld/testsuite/ld-arc/jli-overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arc/jli-overflow.s`
Massive ARC JLI table stress test generated via macro `jlifunc`. It defines over a thousand functions, `jli_s` call sites, and COMDAT `.jlitab` entries `__jli.funcN`. Integration role is overflow/scalability testing for JLI table generation and branch reachability. Study note: macro structure is the important readable part; the repetition is intentional load.
