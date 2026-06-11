# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tprel_add_lo12_overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tprel_add_lo12_overflow.s`
Overflow reproducer for `tprel_add_lo12`. Local TLS object `ff` is sized to the documented maximum (`4096 - 16`), then `i` pushes the access past the limit and `main` does `add x0, x0, #:tprel_lo12:i`. Integration role is boundary diagnostics. Study note: comment explains the TCB-header adjustment.
