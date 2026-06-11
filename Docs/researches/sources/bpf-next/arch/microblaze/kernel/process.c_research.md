# Research: sources/bpf-next/arch/microblaze/kernel/process.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/process.c`
Task/process primitives: `show_regs()`, `copy_thread()`, `start_thread()`, idle hooks, and minimal thread/FPU helpers. It depends on `task_pt_regs()`, `cpu_context`, and assembly return labels like `ret_from_fork`; the most important logic is MSR shaping for child tasks and kernel threads, which is subtle and tightly coupled to `entry.S` restore behavior.
