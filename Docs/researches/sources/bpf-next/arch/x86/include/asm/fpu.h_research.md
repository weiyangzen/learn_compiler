# Research: sources/bpf-next/arch/x86/include/asm/fpu.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fpu.h`
Tiny wrapper that includes the FPU API and defines `kernel_fpu_available()` as always true on x86. Its role is architectural normalization; there is little logic here beyond the assumption that kernel-side FPU support exists.
