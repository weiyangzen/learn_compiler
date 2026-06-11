# Research: sources/bpf-next/include/linux/fpu.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/fpu.h`
- Purpose: small guard header for floating-point kernel code.
- Important symbols: compile-time check on `_LINUX_FPU_COMPILATION_UNIT`, then inclusion of arch-specific `<asm/fpu.h>`.
- Dependencies: architecture FPU support header.
- Integration role: enforces the kernel rule that FP-using code must live in dedicated compilation units with proper save/restore handling.
- Risks: misuse is caught at compile time, not runtime; this header itself offers no API beyond the arch layer.
- Study notes: the linked documentation path in the error is the key breadcrumb for usage rules.
