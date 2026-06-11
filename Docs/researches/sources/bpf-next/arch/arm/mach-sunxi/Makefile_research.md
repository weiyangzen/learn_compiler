# Research: sources/bpf-next/arch/arm/mach-sunxi/Makefile

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sunxi/Makefile`
- Purpose: build wiring for Allwinner machine objects.
- Important symbols/config: `sunxi.o` always under `ARCH_SUNXI`; multi-cluster SMP builds `mc_smp.o` and `headsmp.o`; generic SMP builds `platsmp.o`; `mc_smp.o` is forced to `-march=armv7-a`.
- Dependencies/integration: cleanly separates baseline DT support, simple SMP, and advanced multi-cluster bring-up.
- Risks/study notes: multiple SMP implementations can coexist at build time, so DT enable-method selection determines runtime path.
