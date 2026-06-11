# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ld-le-tiny.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ld-le-tiny.s`
Tiny-model TLSLDM-to-LE relaxation candidate using `adr :tlsldm:global_a0` instead of `adrp/add`. Integration role is the tiny-code-model counterpart to the small-model test. Risk/study: linkers often have separate relaxers per code model.
