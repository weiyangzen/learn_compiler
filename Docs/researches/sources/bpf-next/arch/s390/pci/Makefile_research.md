# Research: sources/bpf-next/arch/s390/pci/Makefile

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/pci/Makefile`
- Purpose: Kbuild manifest for s390 PCI subsystem objects.
- Important symbols/config: `obj-$(CONFIG_PCI)` includes core PCI implementation and support files; `CONFIG_PCI_IOV` adds SR-IOV support; `CONFIG_SYSFS` adds PCI sysfs hooks.
- Dependencies/integration: standard build-time composition only.
- Risks: none in code logic.
- Study notes: `pci.c` is the central orchestration file; many companion objects listed here are required for the full subsystem.
