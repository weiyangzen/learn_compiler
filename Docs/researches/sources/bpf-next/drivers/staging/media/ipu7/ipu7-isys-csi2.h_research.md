# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2.h`
- Purpose: public type/prototype header for CSI-2 receiver objects inside ISYS.
- Important symbols: `struct ipu7_isys_csi2` embeds `struct ipu7_isys_subdev`, holds `av[]` capture outputs, MMIO base, lane/port/PHY mode, IRQ mask, and runtime `stream_count`.
- Configuration: `IPU7_NR_OF_CSI2_VC` is 16, with 1 sink pad and 8 source pads per CSI-2 block.
- Dependencies: ties together `ipu7-isys-subdev.h` and `ipu7-isys-video.h`; forward-declares stream/isys types to avoid cycles.
- Integration role: defines the object passed across ISR, video-setup, and subdev-registration paths.
- Study notes: `legacy_irq_mask` is per-port top-level IRQ selection, distinct from per-port error/sync mask registers.
