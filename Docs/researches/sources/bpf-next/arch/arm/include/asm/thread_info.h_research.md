# Research: sources/bpf-next/arch/arm/include/asm/thread_info.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/thread_info.h`
Purpose: defines low-level per-thread storage and thread flags for ARM. Key symbols/config: thread stack sizing/alignment, `struct cpu_context_save`, `struct thread_info` with CPU/domain/context/TLS/FP/VFP state, saved FP/SP/PC helpers, iWMMXt/VFP hooks, and the `TIF_*` / `_TIF_*` flag bit layout including `_TIF_WORK_MASK`. Dependencies/integration: fundamental to entry code, scheduler, TLS, syscall tracing, seccomp, and FPU state management. Risks/study notes: comments explicitly warn that changing flag layout breaks assembly; stack size grows under KASAN.
