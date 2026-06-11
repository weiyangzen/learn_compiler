# Research: sources/binutils-gdb/sim/testsuite/bpf/ldabs.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/ldabs.s`
Tests BPF socket-buffer-specific absolute and indirect loads (`ldabs*`, `ldind*`) by synthesizing a fake `struct sk_buff` at `0x1000` and a data pointer at offset `0x20`. This is simulator-specific integration code rather than generic ISA validation, and the critical dependency is the configured `--skb-data-offset=0x20`.
