# Research: sources/bpftrace/src/arch/riscv64.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/arch/riscv64.cpp`
Purpose: RISCV64 specialization. Important symbols: `__TARGET_ARCH_riscv`, named integer register mappings, offsets, argument registers `a0`-`a7`, return `a0`, PC `pc`. Dependencies/integration: supports RISC-V register builtins and ABI-aware argument decoding. Risks/study notes: watchpoint mode set is empty; unlike some other arches, no `regs[N]` string aliases are accepted.
