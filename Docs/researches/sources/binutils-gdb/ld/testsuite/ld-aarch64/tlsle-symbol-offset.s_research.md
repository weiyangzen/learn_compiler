# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tlsle-symbol-offset.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tlsle-symbol-offset.s`
TLS Local Exec symbol-plus-addend test. After 4096 bytes of `.tbss` padding, it computes the address of `a+48` using `#:tprel_hi12:` and `#:tprel_lo12_nc:`. Integration role is validating addends against TLS symbols, especially within aggregate/object layouts. Risk/study: the addend is the key feature.
