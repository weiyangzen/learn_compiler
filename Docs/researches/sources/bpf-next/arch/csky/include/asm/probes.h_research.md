# Research: sources/bpf-next/arch/csky/include/asm/probes.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/probes.h`
Declares probe instruction types and the architecture-private metadata used by kprobes/uprobes. `probe_opcode_t`, `probes_handler_t`, and `struct arch_probe_insn` capture the copied instruction, simulator callback, and restore address; `struct arch_specific_insn` wraps this for kprobes. It integrates directly with `kernel/probes/*`; study point is that C-SKY probes may simulate an instruction instead of single-stepping a copied slot.
