# Research: sources/bpf-next/drivers/dma/ioat/Makefile

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/ioat/Makefile`
Purpose: build glue for the Intel IOAT DMA driver objects.

Important symbols/configuration:
- `obj-$(CONFIG_INTEL_IOATDMA) += ioatdma.o`
- `ioatdma-y := init.o dma.o prep.o dca.o sysfs.o`

Dependencies:
- Controlled by `CONFIG_INTEL_IOATDMA`.

Integration role:
- Declares that `dca.o` is part of the composite `ioatdma` module/object.

Risks:
- None in logic; only build composition.

Study notes:
- Useful for locating neighboring implementation units not shown here.
