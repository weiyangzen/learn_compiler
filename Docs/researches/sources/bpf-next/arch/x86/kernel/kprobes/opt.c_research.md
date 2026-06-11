# Research: sources/bpf-next/arch/x86/kernel/kprobes/opt.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kprobes/opt.c`
- Purpose: x86 optprobes implementation, replacing INT3 probes with direct relative jumps into synthesized detour buffers.
- Key symbols/config: `__recover_optprobed_insn()`, the inline assembly detour template (`optprobe_template_*` symbols), `optimized_callback()`, `copy_optimized_instructions()`, `can_optimize()`, `arch_prepare_optimized_kprobe()`, `arch_optimize_kprobes()`, `arch_unoptimize_kprobe()`, `setup_detour_execution()`.
- Dependencies/integration: shares instruction-copy/boost logic with core kprobes, checks reservations from ftrace/alternatives/jump labels/static calls, allocates optinsn slots, and notifies perf text-poke consumers.
- Risks/study notes: optimization requires no jumps into the overwritten region and enough contiguous relocatable bytes for a 5-byte JMP; address distance to detour slot must fit signed 32-bit relative jump; optimized probes preserve overwritten bytes in `copied_insn` for recovery/unoptimization.
