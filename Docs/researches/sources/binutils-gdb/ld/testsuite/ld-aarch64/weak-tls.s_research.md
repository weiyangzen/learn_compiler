# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/weak-tls.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/weak-tls.s`
Weak TLS test. Function `get` computes both TPREL and DTPREL addresses; `dtl` is global weak and `tls` is weak. Integration role is checking linker handling of weak undefined TLS references. Study note: weak TLS semantics differ from ordinary weak symbol resolution.
