# Research: sources/bpf-next/include/uapi/linux/v4l2-common.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/v4l2-common.h`
Purpose: shared V4L2/subdev selection and EDID definitions.

- Important symbols: selection targets (`V4L2_SEL_TGT_*`), selection flags (`V4L2_SEL_FLAG_*`), and `struct v4l2_edid`.
- Dependencies: `linux/types.h`.
- Integration role: common contract used by both `videodev2.h` and `v4l2-subdev.h`; `struct v4l2_edid` carries a userspace pointer for EDID transfer.
- Risks: `edid` is a raw pointer in UAPI, so ioctl handlers and callers must agree on buffer ownership/size. Non-kernel compatibility aliases are marked for future removal.
- Study notes: this header is mostly shared constants plus one pointer-bearing data structure.
