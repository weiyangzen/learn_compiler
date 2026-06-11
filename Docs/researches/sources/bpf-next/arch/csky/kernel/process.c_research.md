# Research: sources/bpf-next/arch/csky/kernel/process.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/process.c`
Implements thread flush/copy, core-register/FPU dump helpers, CPU idle, and exports `cpu_data`. `copy_thread` handles both kernel threads and user forks, setting up switch-stack return paths (`ret_from_kernel_thread` or `ret_from_fork`) and TLS propagation. Integration is scheduler/fork/exec/core-dump machinery; risk is exact stack/register setup for newly spawned tasks.
