# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/workarounds.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/workarounds.h`
Purpose: tiny bitmask catalog of firmware/platform workarounds. `WORKAROUND_CPUFREQ` and `WORKAROUND_CPUHOTPLUG` integrate firmware-provided workaround flags with platform code. Risks/study: only two bits are defined here, so extensibility relies on stable bit allocation.
