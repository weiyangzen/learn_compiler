# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-subdev.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-subdev.h`
- Purpose: declaration header for the generic ISYS subdev wrapper and helper APIs.
- Important symbols: `struct ipu7_isys_subdev` stores `v4l2_subdev`, `supported_codes`, media pads, optional control handler/init hook, and a `source` identifier used later as firmware stream source.
- Dependencies: media entity and V4L2 subdev/control headers.
- Integration role: common embedded base class for CSI-2 receiver instances.
- Study notes: `source` is semantically important beyond media topology; later code uses it as the firmware stream-source/port identifier.
