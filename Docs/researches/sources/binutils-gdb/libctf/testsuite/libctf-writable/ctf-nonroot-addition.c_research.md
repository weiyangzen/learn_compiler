# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-nonroot-addition.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-nonroot-addition.c`
- Simple writable-regression test: adding a non-root enum after a root-visible forward of the same name must create a new type rather than promote the forward.
- Integration role is visibility semantics for type creation; risk is accidental root/nonroot conflation in DTD lookup/promotion code.
