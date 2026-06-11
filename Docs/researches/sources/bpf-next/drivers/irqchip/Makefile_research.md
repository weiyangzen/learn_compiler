# Research: sources/bpf-next/drivers/irqchip/Makefile

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/Makefile`
- Purpose: build dispatch for the irqchip subsystem.
- Important symbols/config: `obj-$(CONFIG_IRQCHIP) += irqchip.o` plus a long config-to-object map for each controller/feature.
- Dependencies/integration: mirrors the Kconfig menu and shows multi-object implementations like GIC v3/v5 and Loongson families.
- Study notes: valuable for locating related source files and understanding which helper objects are shared across variants.
