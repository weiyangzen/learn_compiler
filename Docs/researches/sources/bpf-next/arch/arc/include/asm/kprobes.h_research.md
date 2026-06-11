# Research: sources/bpf-next/arch/arc/include/asm/kprobes.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/kprobes.h`
ARC kprobes definitions. It defines probe opcode types, trap instructions, max instruction/stack sizes, per-probe copied instruction state, and declares arch hooks including `trap_is_kprobe()`. Integration role is dynamic instrumentation. Risk: `flush_insn_slot` is a no-op here, so coherence must be guaranteed elsewhere.
