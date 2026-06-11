# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-113.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-113.s`
Non-checking (`_nc`) TLS low-12 `ldrsb` test. Symbol `v2` is oversized, but `v3` should still avoid overflow diagnostics when accessed with `#:tprel_lo12_nc`. Integration role is proving that `_nc` relocations suppress range checking. Risk/study: comments encode expected linker behavior.
