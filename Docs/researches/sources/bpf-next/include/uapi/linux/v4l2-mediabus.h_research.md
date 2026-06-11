# Research: sources/bpf-next/include/uapi/linux/v4l2-mediabus.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/v4l2-mediabus.h`
Purpose: media-bus pixel format and frame-format UAPI for subdevices.

- Important symbols: `V4L2_MBUS_FRAMEFMT_SET_CSC`, `struct v4l2_mbus_framefmt`, and the userspace-only deprecated `enum v4l2_mbus_pixelcode` aliases generated from `MEDIA_BUS_FMT_*`.
- Dependencies: `linux/media-bus-format.h`, `linux/types.h`, `linux/videodev2.h`.
- Integration role: expresses a format on an internal media bus, including width/height/code plus colorspace, encoding, quantization, transfer function, and a small flag field.
- Risks: the YCbCr/HSV encoding field is a union, so interpretation depends on the format class. Reserved fields should be zeroed. The old `v4l2_mbus_pixelcode` enum is frozen and deprecated.
- Study notes: this header matters most when following pad-to-pad negotiation in media-controller/subdev pipelines rather than userspace capture node formats.
