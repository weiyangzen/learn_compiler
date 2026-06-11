# Research: sources/bpf-next/arch/arm/mach-mediatek/Makefile

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mediatek/Makefile`
- Builds `mediatek.o` always and `platsmp.o` when `CONFIG_SMP` is enabled.
- Integration role: single-core boot and timer init live separately from SMP boot code.
