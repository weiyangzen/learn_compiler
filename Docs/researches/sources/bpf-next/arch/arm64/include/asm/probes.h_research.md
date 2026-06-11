# Research: sources/bpf-next/arch/arm64/include/asm/probes.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/probes.h`
Purpose: minimal arch-specific probe instruction metadata. It defines `probes_handler_t`, `arch_probe_insn`, and, under `CONFIG_KPROBES`, `kprobe_opcode_t` plus `arch_specific_insn` with XOL state (`xol_insn`, `xol_restore`). Integration: consumed by kprobes/uprobe plumbing; risk is ABI correctness of the copied instruction format.
