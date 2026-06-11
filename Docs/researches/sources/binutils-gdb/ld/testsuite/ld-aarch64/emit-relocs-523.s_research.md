# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-523.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-523.s`
TLS Local Dynamic `dtprel_g2` large-offset emitter. `v1` is 64 KiB so `v2` exercises the high 16-bit DTPREL chunk with `movk x29, #:dtprel_g2:v2`. Integration role is DTPREL slice relocation coverage.
