# Research: sources/bpf-next/arch/arm/mach-rockchip/Makefile

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rockchip/Makefile`
Builds `rockchip.o` always, `pm.o sleep.o` for suspend, and `headsmp.o platsmp.o` for SMP; `platsmp.o` is compiled with `-march=armv7-a`. That flag is ABI-relevant because the SMP object uses ARMv7-only instructions.
