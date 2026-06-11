# Research: sources/bpf-next/drivers/hsi/controllers/Makefile

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/controllers/Makefile`
- Purpose: assembles the OMAP SSI controller module.
- Important configuration: `omap_ssi-objs` combines `omap_ssi_core.o` and `omap_ssi_port.o`; `obj-$(CONFIG_OMAP_SSI)` emits `omap_ssi.o`.
- Integration role: explicitly splits controller-global logic from per-port logic into one loadable unit.
- Study notes: useful when tracing symbol ownership: controller registration and global IRQ live in `omap_ssi_core.c`, port IRQ/PIO/DMA flow live in `omap_ssi_port.c`.
