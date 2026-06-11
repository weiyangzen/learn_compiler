# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/cpu-feature-overrides.h`
Purpose: hard overrides for Linux CPU feature probing on BCM63xx BMIPS-class parts. Key macros pin capabilities like TLB/cache/LLSC/cacheline sizes and conditionally suppress `cpu_has_dc_aliases` unless `CONFIG_SYS_HAS_CPU_BMIPS4350`; integration role is compile-time shaping of generic MIPS code paths. Risks/study: the file assumes all BCM63xx CPUs are close enough to one profile, so mixed-part support depends on Kconfig partitioning.
