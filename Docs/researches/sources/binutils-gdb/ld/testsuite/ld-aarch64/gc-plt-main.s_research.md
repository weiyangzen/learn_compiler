# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt-main.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt-main.s`
Root `_start` for GC/PLT tests, calling external `foo` and defining global data `var`. Integration role is making selected code/data live so the linker can decide which PLT/GOT relocs survive GC. Risk/study: tiny file, but it establishes the reachability frontier.
