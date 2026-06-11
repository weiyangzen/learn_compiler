# Research: sources/bpf-next/arch/loongarch/kernel/kprobes.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/kprobes.c`
Purpose: software kprobe backend using break instructions, out-of-line single-step slots, and simulation for branch/PC-relative instructions. Important symbols are `arch_prepare_kprobe`, `arch_arm_kprobe`, `kprobe_breakpoint_handler`, `kprobe_singlestep_handler`, `kprobe_fault_handler`, and helpers for nesting and IRQ flag preservation. Dependencies include break encodings from `asm/break.h`, instruction classification/simulation from `inst.c`, and kprobe core per-CPU state. Integration role: dynamic probe insertion on kernel text, with simulation fallback where relocating the instruction is unsafe. Risks/study notes: interrupt disabling around single-step is essential to avoid stepping into interrupt handlers; branch-like instructions are simulated rather than executed from slot, so any decode gap becomes probe-unsafeness.
