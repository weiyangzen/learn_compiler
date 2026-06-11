# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-259.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-259.s`
Like `258.s`, but uses `.hword dummy` to force a 16-bit relocation-sized datum. Integration role is relocation-size diagnostics or emission behavior for halfword references. Risk/study: easily overflows on real addresses, so harness expectations matter.
