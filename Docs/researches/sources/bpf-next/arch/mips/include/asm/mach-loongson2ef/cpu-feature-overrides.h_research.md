# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cpu-feature-overrides.h`
Purpose: Loongson2E/2F CPU feature profile. It sets 64-bit/cache/LLSC/watch/TLB characteristics consistent with legacy Loongson2 cores, integrating generic MIPS code with these CPUs. Risks/study: sparse compared with newer Loongson64 headers; feature assumptions come from older probe behavior.
