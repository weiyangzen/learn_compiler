# Research: sources/binutils-gdb/sim/testsuite/bpf/endle.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/endle.s`
Little-endian counterpart to `endbe.s`: `endbe` must swap, `endle` must act as a truncating no-op. Together the pair give cross-endian coverage for the same ISA instructions.
