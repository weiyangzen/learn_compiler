# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/rela-idempotent.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/rela-idempotent.s`
Explicit `.reloc` test showing RELA relocations must ignore existing contents at the relocation site. Symbols `l` and `q` are initialized with nonzero data, then self-relocated with addends. Integration role is validating idempotent application semantics. Risk/study: this is a precise ABI-behavior check.
