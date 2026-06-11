# Research: sources/bpf-next/arch/riscv/kernel/tests/Makefile

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/Makefile`
Top-level Makefile for RISC-V kernel tests. It conditionally descends into `module_test/` and `kprobes/` based on the two Kconfig symbols.

Integration role is build orchestration only. No logic risk beyond config wiring.
