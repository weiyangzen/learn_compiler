# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local.s`
Non-hidden/local VAX PLT/locality test defining `foo_global` and `foo_local`, both calling the full symbol matrix. Purpose is baseline call relocation behavior without hidden attributes on the callers. Integration complements the PIC hidden variants. Study note: compare output with hidden/rehidden caller cases.
