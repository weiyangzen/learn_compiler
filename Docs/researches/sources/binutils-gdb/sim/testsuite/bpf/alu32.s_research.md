# Research: sources/binutils-gdb/sim/testsuite/bpf/alu32.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/alu32.s`
Parallel to `alu.s`, but for ALU32 operations where upper 32 bits must often remain untouched rather than sign-extend. Integration role is confirming the simulator distinguishes 32-bit and 64-bit eBPF execution semantics correctly.
