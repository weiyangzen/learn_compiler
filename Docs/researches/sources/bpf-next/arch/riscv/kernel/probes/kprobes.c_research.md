# Research: sources/bpf-next/arch/riscv/kernel/probes/kprobes.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/kprobes.c`
- Purpose: full kprobes backend: preparation, breakpoint planting/removal, single-step slot execution, simulation, reentry handling, and blacklist population.
- Important symbols: `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`, `kprobe_breakpoint_handler()`, `kprobe_single_step_handler()`, `kprobe_fault_handler()`.
- Dependencies: text patching, instruction-length helpers, kprobe slots, extable fixups, per-CPU current probe state.
- Integration role: architecture trap-time engine behind generic kprobes.
- Risks: local IRQ state is manipulated to avoid stepping into interrupt handlers between breakpoint return and out-of-line execution. Reentry states are subtle and unexpected recursive states lead to `BUG()`.
- Study notes: slot execution appends a 32-bit `BUG` instruction after the copied instruction to trap when single-step completes.
