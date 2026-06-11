# Research: sources/bpf-next/arch/powerpc/include/asm/fpu.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fpu.h`
- Purpose: minimal kernel FPU usage API for PowerPC.
- Important symbols: `kernel_fpu_available()`, `kernel_fpu_begin()`, `kernel_fpu_end()`.
- Dependencies/integration: uses `cpu_has_feature(CPU_FTR_FPU_UNAVAILABLE)`, `enable_kernel_fp()`, `disable_kernel_fp()`, and preemption control.
- Risks/study notes: callers must pair begin/end correctly; the interface only serializes with preemption, not broader locking.
