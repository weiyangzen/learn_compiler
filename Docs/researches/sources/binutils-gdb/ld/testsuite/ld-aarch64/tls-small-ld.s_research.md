# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-small-ld.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-small-ld.s`
Small-model TLS Local Dynamic relocation emitter. It uses `add x1, x2, #:tlsldm_lo12_nc:dummy` and `adrp x0, :tlsldm:dummy`. Integration role is raw emission of TLSLDM relocations. Study note: comment names the BFD relocation kinds explicitly.
