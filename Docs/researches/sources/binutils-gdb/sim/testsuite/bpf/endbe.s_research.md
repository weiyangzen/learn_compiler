# Research: sources/binutils-gdb/sim/testsuite/bpf/endbe.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/endbe.s`
Big-endian eBPF test for `endle` and `endbe`: on BE targets `endle` must byte-swap and truncate for smaller sizes, while `endbe` should be a no-op except truncation. Configuration is embedded in comments (`#as --EB`, `#ld --EB`, `#sim -E big`), so this file is both code and test-harness configuration.
