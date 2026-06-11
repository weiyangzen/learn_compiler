# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-got.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-got.s`
GOT-reference fixture for RELR-enabled links. `_start` loads GOT entries for local, hidden, global, absolute, weak-undef, and `_DYNAMIC` symbols. Integration role is checking interaction between GOT relocation generation and RELR packing. Risk/study: absolute symbol through `:got:` is a useful corner case.
