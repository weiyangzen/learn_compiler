# Research: sources/bpf-next/arch/arm/mach-imx/Makefile

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/Makefile`
- Purpose: build map for the i.MX mach layer.
- Important symbols/config: always `cpu.o system.o irq-common.o`; conditionally builds SoC CPU/revision files, IRQ controller drivers, cpuidle, SMP/hotplug, suspend/resume, PM, and per-SoC machine descriptors.
- Dependencies/integration/risk: useful for understanding which helpers are shared versus SoC-specific; many objects are tied to `CONFIG_CPU_IDLE`, `CONFIG_SUSPEND`, and `CONFIG_ARM_CPU_SUSPEND`.
