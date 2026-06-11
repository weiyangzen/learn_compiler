# Research: sources/bpf-next/arch/x86/include/asm/simd.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/simd.h`
- Very small policy header: `may_use_simd()` just delegates to `irq_fpu_usable()`.
- Integration role is a safe/cheap gate for SIMD usage in kernel code. Study note: policy is intentionally narrow; actual FPU/SIMD state handling is elsewhere.
