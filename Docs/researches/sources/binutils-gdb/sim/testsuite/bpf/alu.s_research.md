# Research: sources/binutils-gdb/sim/testsuite/bpf/alu.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/alu.s`
eBPF ALU64 simulator test covering add/sub/mul/div/and/or/lsh/rsh/arsh/mod/xor/neg, with explicit comments noting unsigned division/mod and sign-extension behavior of immediates. It depends on `bpf/testutils.inc` assertion macros; the study value is high because many checks are about width/sign rules, not just arithmetic.
