# Research: sources/bpf-next/arch/csky/include/asm/kprobes.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/kprobes.h`
- Purpose: architecture kprobes declarations and per-CPU control structures.
- Key symbols/config: `MAX_INSN_SIZE 1`, `struct prev_kprobe`, `struct kprobe_step_ctx`, `struct kprobe_ctlblk`, handlers for breakpoint/single-step/fault/trampoline.
- Dependencies/integration: generic kprobes plus `asm/probes.h`; only active under `CONFIG_KPROBES`.
- Risks: probe single-step state is architecture-specific and trap-handling sensitive.
- Study notes: declaration layer; implementation is elsewhere.
