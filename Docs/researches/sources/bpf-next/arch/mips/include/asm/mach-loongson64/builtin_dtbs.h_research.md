# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/builtin_dtbs.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/builtin_dtbs.h`
Purpose: extern declarations for built-in Loongson64 DTBs. The symbols point to linker-emitted blob starts for multiple board/core-count variants, integrating fallback device tree selection with platform boot code. Risks/study: only symbol names are here; selection logic is elsewhere.
