# Research: sources/bpf-next/include/linux/usb/uvc.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/uvc.h`
Purpose: internal UVC helper definitions for GUID-based entity/format lookup. Important symbols: many GUID macros for UVC entities, extension units, and pixel formats; `uvc_format_desc`; `uvc_format_by_guid()`. Dependencies: none beyond standard types implied by includers. Integration role: shared format/entity identifiers for UVC drivers and helpers parsing descriptors or matching proprietary extension units. Risks: GUID constants are wire-format little-endian byte arrays, not textual UUIDs; misuse of isight/nonstandard GUID variants can mis-detect formats. Study notes: header comment includes a UUID conversion recipe, useful when mapping `lsusb` GUIDs to these macros.
