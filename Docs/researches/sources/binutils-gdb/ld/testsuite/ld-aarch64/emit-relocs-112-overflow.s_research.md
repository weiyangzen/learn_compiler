# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-112-overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-112-overflow.s`
Overflow case for `R_AARCH64_TLSLE_LDST8_TPREL_LO12`-style relocation via `ldrsb ... #:tprel_lo12:v2`. `v1` is padded to 4096 bytes so `v2` lands just past the low-12-bit limit. Integration role is negative relocation-range testing. Study note: many `emit-relocs-*overflow.s` files follow this exact size-boundary pattern.
