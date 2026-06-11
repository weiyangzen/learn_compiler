# Research: sources/binutils-gdb/ld/testsuite/ld-arc/tls-dtpoff.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arc/tls-dtpoff.s`
ARC TLS DTP offset test. It performs `add_s r0,r0,@palette@dtpoff+2048` and defines TLS object `palette` in `.tbss`. Integration role is checking that the linker resolves `@dtpoff` addends correctly. Study note: comment says “palette is resolved by the linker,” which is the whole point.
