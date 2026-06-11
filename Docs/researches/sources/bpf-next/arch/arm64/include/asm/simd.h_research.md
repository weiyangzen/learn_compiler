# Research: sources/bpf-next/arch/arm64/include/asm/simd.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/simd.h`
Purpose: kernel-mode SIMD usability checks and scoped acquisition helpers. `may_use_simd()` gates on finalized CPU capabilities, FPSIMD support, and non-hardirq/non-NMI context; `DEFINE_LOCK_GUARD_1` and `scoped_ksimd()` wrap `kernel_neon_begin/end`. Risk: the positive result is explicitly only transient until the next preemption/softirq boundary.
