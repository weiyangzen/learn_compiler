# Research: sources/bpf-next/include/uapi/linux/media-bus-format.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/media-bus-format.h`
- Purpose: numeric registry of media-bus pixel/data formats used on internal video links.
- Important symbols: `MEDIA_BUS_FMT_*` across RGB, YUV/greyscale, Bayer, JPEG, vendor-specific, HSV, metadata, with stable explicit numeric assignments.
- Dependencies/configuration: standalone constant header.
- Integration role: consumed by V4L2 subdevice/media-controller pipelines to negotiate source/sink bus formats on pads and links.
- Risks: names encode transfer packing, endianness, component order, padding, and samples-per-pixel; confusing similarly named formats is a common interoperability bug. Values are intentionally explicit and insertion-stable.
- Study notes: the introductory comment explains the naming grammar (`1X16`, `2X8`, `PADHI`, `BE/LE`, etc.); that is the key to decoding unfamiliar format constants.
