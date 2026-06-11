# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/csi2.h

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/csi2.h`
- Purpose: shared interface/header for the CSI-2 submodule.
- Important symbols: pad/channel counts, `enum csi2_mode`, `enum csi2_compression_mode`, discard table indexing, `struct csi2_device`, and the exported lifecycle/control APIs.
- Integration role: consumed by `cfe.c` to configure CSI2 channels and receive IRQ callbacks.
- Study note: `struct csi2_device` combines media-subdevice state with hardware error accounting, so it is both a graph entity and low-level transport controller.
