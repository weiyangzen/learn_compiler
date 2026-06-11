# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-15.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-15.s`
GOT-only IFUNC access test. `foo` loads `ifunc` via `:got:`/`#:got_lo12:` and returns; `ifunc` is a global IFUNC definition in the same file. Integration role is checking GOT relocation generation for IFUNC addresses without a call.
