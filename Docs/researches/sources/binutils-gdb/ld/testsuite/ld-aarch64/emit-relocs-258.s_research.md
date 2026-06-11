# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-258.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-258.s`
Small literal-pool relocation fixture with `ldr x0, .L1` and `.word dummy`. It likely tests relocation size/overflow handling for a 32-bit data word referencing code. Study note: symbol `dummy` is both the function label and relocation target.
