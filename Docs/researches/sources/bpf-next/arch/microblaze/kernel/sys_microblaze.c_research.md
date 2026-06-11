# Research: sources/bpf-next/arch/microblaze/kernel/sys_microblaze.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/sys_microblaze.c`
Architecture syscall shims for `mmap` and `mmap2`. They validate page-offset granularity then forward to `ksys_mmap_pgoff()`, so the file’s role is mostly ABI adaptation between 32-bit userspace calling conventions and generic MM code.
