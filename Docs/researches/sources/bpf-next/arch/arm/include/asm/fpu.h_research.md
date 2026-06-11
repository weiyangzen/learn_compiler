# Research: sources/bpf-next/arch/arm/include/asm/fpu.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/fpu.h`
Purpose: generic kernel-FPU abstraction mapped onto ARM NEON helpers. `kernel_fpu_available`, `kernel_fpu_begin`, and `kernel_fpu_end` alias NEON capability and critical-section primitives. Integration role is letting generic code use “FPU” terminology on ARM. Risks/study: availability is tied specifically to NEON, not a broader FP model.
