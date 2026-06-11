# Research: sources/bpf-next/arch/arm/include/asm/kprobes.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/kprobes.h`
Purpose: ARM kprobes arch definitions. Important symbols are `MAX_INSN_SIZE`, `kprobe_opcode_t`, per-CPU `kprobe_ctlblk`, fault/remove hooks, optimized-probe template symbol declarations, and `arch_optimized_insn` layout. Depends on generic kprobes plus ARM probes support. Risks/study: optimized probes assume fixed-size ARM instruction copying and template layout; Thumb/ARM complexities are handled elsewhere.
