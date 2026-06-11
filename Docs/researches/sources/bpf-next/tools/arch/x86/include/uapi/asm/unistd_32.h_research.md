# Research: sources/bpf-next/tools/arch/x86/include/uapi/asm/unistd_32.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/unistd_32.h`
- Defines a small subset of 32-bit syscall numbers (`fork`, `execve`, `getppid`, `futex`, `perf_event_open`, etc.) behind `#ifndef` guards.
- Integration role is tools which only need a limited syscall set without pulling the full kernel-generated table. Risk is incompleteness by design: this is a curated subset, not a full ABI header.
