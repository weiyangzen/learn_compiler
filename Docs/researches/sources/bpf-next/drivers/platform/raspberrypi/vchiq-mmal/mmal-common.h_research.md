# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-common.h

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-common.h`
- Purpose: Common MMAL-side helper definitions used by the BCM2835 MMAL driver.
- Key symbols: `MMAL_FOURCC`, `MMAL_MAGIC`, `MMAL_TIME_UNKNOWN`; data structures `mmal_fmt`, `mmal_buffer`, `mmal_colourfx`.
- Dependencies: V4L2/videobuf2 types are embedded (`struct vb2_v4l2_buffer`), so layout matters for the driver’s internal buffer handling.
- Integration role: provides core format/buffer metadata shared by the MMAL implementation.
- Risks/study notes: `struct mmal_buffer` requires `vb` first, which is a layout constraint for container casting; `mmal_fmt` captures both V4L2-facing and MMAL-facing format identity.
