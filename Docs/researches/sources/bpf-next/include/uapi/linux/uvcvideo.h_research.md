# Research: sources/bpf-next/include/uapi/linux/uvcvideo.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/uvcvideo.h`
Purpose: UAPI for USB Video Class driver-specific controls and metadata buffers.

- Important symbols: control data types (`UVC_CTRL_DATA_TYPE_*`), control flags (`UVC_CTRL_FLAG_*`), UVC-specific V4L2 control IDs (`V4L2_CID_UVC_REGION_OF_INTEREST_*`), `struct uvc_xu_control_mapping`, `struct uvc_xu_control_query`, `UVCIOC_CTRL_MAP`, `UVCIOC_CTRL_QUERY`, and `struct uvc_meta_buf`.
- Dependencies: `linux/ioctl.h`, `linux/types.h`; it also assumes V4L2 control ID namespace definitions are available through include ordering.
- Integration role: bridges vendor/UVC extension-unit controls into V4L2, and defines the metadata-node payload format used alongside video capture.
- Risks: `__user` pointers in mappings/queries make this a pointer-bearing ioctl ABI; callers must zero reserved fields and manage userspace buffers correctly. `uvc_meta_buf` is variable-length and packed, so parsing must use `length` rather than `sizeof`.
- Study notes: the two main surfaces are extension-unit control plumbing and per-payload metadata capture. ROI auto flags are bitmasks, not enums.
