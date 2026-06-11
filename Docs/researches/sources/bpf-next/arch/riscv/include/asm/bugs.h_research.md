# Research: sources/bpf-next/arch/riscv/include/asm/bugs.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/bugs.h`
Declares the RISC-V mitigation state enum and the public API for the T-Head ghostwrite mitigation flow. It is a small integration header; the main study point is the ordered semantic of `UNAFFECTED`, `MITIGATED`, then `VULNERABLE`.
