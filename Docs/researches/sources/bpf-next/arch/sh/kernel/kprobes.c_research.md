# Research: sources/bpf-next/arch/sh/kernel/kprobes.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/kprobes.c`
- Purpose: software kprobes/kretprobes implementation using SH breakpoints; arms/disarms probes, emulates single-step by planting temporary probes on successor instructions, and provides a trampoline for return probes.
- Integration: per-CPU `current_kprobe` and saved-opcode slots coordinate nested probes and post-step restoration; exception notifications stop generic handling when a probe consumed the trap. Risk/study: branch-target calculations in `prepare_singlestep()` deserve scrutiny, especially sign handling for displacement-based branches and delay-slot cases.
