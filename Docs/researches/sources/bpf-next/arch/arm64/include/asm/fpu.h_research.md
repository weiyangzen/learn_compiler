# Research: sources/bpf-next/arch/arm64/include/asm/fpu.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/fpu.h`
Purpose: simple kernel-FPU wrapper layered on kernel NEON support. Key symbols: `kernel_fpu_available()`, `kernel_fpu_begin()`, `kernel_fpu_end()`. Depends on `cpu_has_neon()`, preemption state, and `kernel_neon_begin/end`; integrates with kernel code temporarily borrowing FP/NEON state. Risks/study: only safe in task context and explicitly BUGs otherwise.
