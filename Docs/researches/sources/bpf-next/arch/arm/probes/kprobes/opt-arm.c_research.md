# Research: sources/bpf-next/arch/arm/probes/kprobes/opt-arm.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/opt-arm.c`
- Purpose: ARM optprobes implementation that replaces a probed instruction with a branch into a generated template for faster handling.
- Important symbols: in-assembly `optprobe_template_*` labels, `arch_prepare_optimized_kprobe()`, `arch_optimize_kprobes()`, `arch_unoptimize_kprobe()`, `arch_remove_optimized_kprobe()`, `optimized_callback()`, `can_kprobe_direct_exec()`.
- Dependencies: `arm_gen_branch()`, optinsn slot allocator, `register_usage_flags` and `stack_space` produced during normal kprobe preparation, text patching helpers.
- Integration role: second-stage optimization layered on top of regular kprobe decode. It reuses decoded metadata to decide whether the original instruction can be executed directly during template restore instead of single-step emulation.
- Risks: limited to ARM mode and 32 MiB branch reach; stack protection immediate must fit ARM immediate encoding here, effectively capped at 255 minus `pt_regs` size; direct-exec optimization is disabled if PC is used.
- Study notes: the template saves/restores registers as a synthetic `pt_regs`, calls back into generic kprobe logic, then optionally executes the original instruction inline before branching back.
