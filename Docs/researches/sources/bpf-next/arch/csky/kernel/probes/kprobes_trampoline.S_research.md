# Research: sources/bpf-next/arch/csky/kernel/probes/kprobes_trampoline.S

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/probes/kprobes_trampoline.S`
Tiny assembly trampoline for kretprobes. It saves ftrace-style registers, calls `trampoline_probe_handler`, uses its return value as the resumed LR, restores registers, and returns. Integration is with `arch_prepare_kretprobe()` in `kprobes.c`.
