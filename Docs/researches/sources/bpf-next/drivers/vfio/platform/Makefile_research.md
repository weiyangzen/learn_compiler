# Research: sources/bpf-next/drivers/vfio/platform/Makefile

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/Makefile`
Purpose: object composition for VFIO platform support. `vfio-platform-base.o` aggregates `vfio_platform_common.o` and `vfio_platform_irq.o`, `vfio-platform.o` is the generic platform binder, `vfio-amba.o` is the AMBA binder, and `reset/` is built under `CONFIG_VFIO_PLATFORM_BASE`. Integration note: this layout makes the common reset/IRQ/MMIO logic reusable across both platform and AMBA frontends.
