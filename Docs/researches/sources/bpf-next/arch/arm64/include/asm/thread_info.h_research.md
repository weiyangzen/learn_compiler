# Research: sources/bpf-next/arch/arm64/include/asm/thread_info.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/thread_info.h`
Purpose: low-level per-task state required by entry code. It defines `struct thread_info` (flags, optional TTBR0, preempt union, optional SCS/MPAM, cpu id), saved PC/SP/FP helpers, `TIF_*` bit numbers, and init macros. Risk: layout is shared with assembly and `preempt.h`; bit positions are part of fast-path ABI and cannot drift casually.
