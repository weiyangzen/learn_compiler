# Research: sources/bpf-next/arch/arm/probes/kprobes/core.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/core.c`
- Purpose: main ARM kprobes runtime: prepare/disarm/remove probes, decode target instructions, handle breakpoint traps, manage single-stepping, retprobes, and undef-hook registration.
- Important symbols: `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `kprobes_remove_breakpoint()`, `arch_disarm_kprobe()`, `kprobe_handler()`, `kprobe_fault_handler()`, `__kretprobe_trampoline`, `arch_prepare_kretprobe()`, `arch_init_kprobes()`, `arch_within_kprobe_blacklist()`.
- Dependencies: ARM/Thumb decoders and action/checker arrays, instruction slots, text patching, stop_machine synchronization, undef hooks, per-CPU `current_kprobe` state.
- Integration role: central control path from probe registration through trap handling. `arch_prepare_kprobe()` selects the correct ISA decoder, attaches rewritten slot code if needed, and rejects unsafe stack usage.
- Risks: heavy dependence on exact PC/Thumb-state semantics; recursive probe handling is limited to one nested level and treats deeper reentry as BUG; breakpoint removal races are handled by restart-only fallback.
- Study notes: `arch_prepare_kprobe()`’s `stack_space` filter is a hard safety gate and directly consumes checker metadata; Thumb wide/narrow detection drives both decode choice and trap stepping size.
