# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gd-ie-2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gd-ie-2.s`
Local-symbol TLS relaxation test where IE access to `y` appears before a TLSDESC-style access to the same symbol; comments expect the latter to relax to IE. Integration role is proving cross-reference-based relaxation even when the sequences are different shapes. Study note: good reproducer for nonlocal optimization logic.
