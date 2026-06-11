# Research: sources/bpf-next/drivers/usb/gadget/function/uvc_configfs.h

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uvc_configfs.h`
- Purpose: defines the configfs-backed UVC descriptor wrapper types used by `uvc_configfs.c`.
- Important symbols: `to_f_uvc_opts()`, `to_uvcg_*()` container helpers; `UVCG_STREAMING_CONTROL_SIZE` fixed to `1`; wrapper structs for control headers, formats, frames, color matching, and extension units.
- Dependencies/integration: includes `u_uvc.h`, so these types sit directly on top of the core gadget/UVC function state; descriptor structs embed standard UVC descriptor layouts or packed local equivalents.
- Risks: `struct uvcg_frame::frame` and `struct uvcg_extension_unit_descriptor` are packed ABI-shaped layouts, so field ordering matters; several structs carry owned pointers (`dw_frame_interval`, `baSourceID`, `bmControls`) whose allocation discipline is enforced in `.c`.
- Study notes: `struct uvcg_format` is the central node linking frames, `bmaControls`, and a color matching descriptor; `struct uvcg_streaming_header` holds a list of linked formats that later becomes the class descriptor array.
