# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/cpu-feature-overrides.h`
Purpose: Loongson64 CPU feature profile. It sets 64-bit/cache/LLSC/WSBH/store-fill related macros and some Loongson-specific properties such as `cpu_has_mac2008_only`, integrating generic MIPS code with Loongson3-era cores. Risks/study: this profile is more specialized than Loongson2EF and intentionally diverges from generic MIPS64 assumptions.
