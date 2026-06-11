# Research: sources/bpf-next/drivers/usb/gadget/function/uvc_configfs.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uvc_configfs.c`
- Purpose: implements the configfs surface for the UVC gadget function, building the `control/` and `streaming/` trees and translating configfs items/links into in-memory UVC descriptor state under `struct f_uvc_opts`.
- Important symbols: `uvcg_config_group_type` drives recursive group creation; `UVC_ATTR*` macros generate configfs attributes; `__uvcg_iter_item_entries()` parses newline-delimited numeric arrays; `uvcg_streaming_class_allow_link()` materializes descriptor arrays for FS/HS/SS class views; `uvcg_attach_configfs()` is the entry point.
- Dependencies/integration: relies on configfs, UVC descriptor macros/types from `<linux/usb/uvc.h>` and local container helpers from `uvc_configfs.h`; mutates `f_uvc_opts` fields consumed later by the UVC function and V4L2 path.
- Risks: many handlers navigate parents with hard-coded `ci_parent` chains, so hierarchy changes are brittle; mutability checks are inconsistent across attributes (`opts->refcnt`/`linked` sometimes enforced, sometimes not); raw GUID attributes copy binary bytes directly rather than parsing text; dynamic descriptor arrays (`baSourceID`, `bmControls`, frame intervals, class arrays) depend on careful lifetime handling.
- Study notes: control/header, extension units, streaming headers, formats, frames, and color matching each map almost 1:1 to UVC descriptor blocks; symlink operations are semantically important because they establish descriptor ordering and cross-references, not just filesystem links.
