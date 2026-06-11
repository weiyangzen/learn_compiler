# Research: sources/bpf-next/arch/microblaze/kernel/asm-offsets.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/asm-offsets.c`
Generates numeric offsets for `pt_regs`, `task_struct`, `thread_info`, `cpu_context`, and `cpuinfo` into assembly-readable headers via `DEFINE()`. This is the hard ABI bridge between C structs and `entry.S`/`hw_exception_handler.S`; risk is total breakage if structs change without rebuilding generated offsets.
