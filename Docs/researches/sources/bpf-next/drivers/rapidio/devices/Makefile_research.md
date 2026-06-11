# Research: sources/bpf-next/drivers/rapidio/devices/Makefile

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/rapidio/devices/Makefile`
- Purpose: build wiring for RapidIO device drivers and userspace-facing helpers.
- Important symbols/config: `tsi721_mport.o` is built from `tsi721.o`, with `tsi721_dma.o` added only when `CONFIG_RAPIDIO_DMA_ENGINE`; `rio_mport_cdev.o` is built under `CONFIG_RAPIDIO_MPORT_CDEV`.
- Dependencies/integration: separates controller support from the generic mport character device.
- Risks/study notes: the Tsi721 feature set is split across compilation units, so behavior in `tsi721.c` depends on whether DMA-engine support is compiled in.
