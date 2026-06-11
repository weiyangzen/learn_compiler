# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw.h

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw.h`
- Purpose: public hardware-facing interface for the rest of the driver stack.
- Important symbols/configuration: internal control IDs `PVR2_CID_*`, input values `PVR2_CVAL_INPUT_*`, stream config enum `enum pvr2_config`, driver master states `PVR2_STATE_*`, and exported APIs for lifecycle, controls, streaming, GPIO, firmware/debug access, and state reports.
- Dependencies: USB, V4L2 device headers, stream/control abstractions from local headers.
- Integration role: contract consumed by context, sysfs, V4L2, debug, and likely DVB layers without exposing the full private `struct pvr2_hdw`.
- Risks: header mixes stable API with debugging and low-level transport helpers, so callers can bypass higher-level sequencing if misused.
- Study notes: map each exported function here back to its implementation in `pvrusb2-hdw.c`; the comments on `PVR2_STATE_*` summarize the intended lifecycle well.
