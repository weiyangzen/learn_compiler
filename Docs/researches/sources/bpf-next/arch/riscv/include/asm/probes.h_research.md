# Research: sources/bpf-next/arch/riscv/include/asm/probes.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/probes.h`
Minimal arch-specific probe instruction metadata shared by kprobes/uprobes. It defines `probe_opcode_t`, `probes_handler_t`, `arch_probe_insn`, and `arch_specific_insn` under `CONFIG_KPROBES`. Integration role is giving trap/probe code a place to store original instruction bytes plus a simulation handler and restore address; risk is mostly ABI coupling with probe backends.
