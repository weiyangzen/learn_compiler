# Research: sources/bpf-next/arch/arm64/kernel/stacktrace.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/stacktrace.c`
Purpose: kernel and user stack unwinding for arm64, including reliable unwinds, BPF stack walking, and backtrace dumping. Important symbols are `struct kunwind_state`, the `kunwind_init_*` family, `kunwind_next_*`, `kunwind_stack_walk`, `arch_stack_walk`, `arch_stack_walk_reliable`, `arch_bpf_stack_walk`, `dump_backtrace`, and the AArch64/AArch32 user unwind helpers. Dependencies include frame-record metadata, per-stack descriptors from `asm/stacktrace.h`, PAC stripping helpers, optional function-graph tracer and kretprobe recovery, SDEI/EFI/overflow stack discovery, and safe user memory reads. Risks: reliable unwinds intentionally stop at exception boundaries, blocked-task unwinding is only valid if the task is stably parked in `cpu_switch_to()`, and both kernel/user unwind correctness depend on monotonic frame-pointer chains and precise metadata conventions.
