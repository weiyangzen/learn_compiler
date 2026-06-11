# Research: sources/bpf-next/arch/riscv/include/asm/insn-def.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/insn-def.h`
Provides low-level instruction construction macros/macros-as-strings for RV instructions and special ops like HFENCE, CBO, PREFETCH, and pause/WRS encodings. It underpins inline asm and assembly sources that need exact encodings; risks are opcode field mistakes and config-dependent `.insn` vs `.4byte` emission differences.
