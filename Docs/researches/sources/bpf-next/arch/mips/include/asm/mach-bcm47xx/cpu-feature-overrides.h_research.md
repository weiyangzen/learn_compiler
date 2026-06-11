# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/cpu-feature-overrides.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/cpu-feature-overrides.h`
BCM47xx compile-time CPU feature overrides. It sets a base 4K-class 32-bit profile, but several features (`cpu_has_watch`, `cpu_has_mips32r2`, `cpu_has_dsp`, `cpu_has_vint`, cache-line size, perf-counter interrupt bit) depend on whether the build targets BCMA-only or SSB-only. Integration role is compile-time specialization of generic MIPS code for Broadcom platform variants. Risks/study notes: mixed `CONFIG_BCM47XX_BCMA`/`CONFIG_BCM47XX_SSB` cases are intentionally special, so this header deserves scrutiny when platform support combinations change.
