# Research: sources/bpf-next/drivers/media/common/uvc.c

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/uvc.c`
- Common UVC format lookup table: maps 16-byte UVC GUIDs to V4L2 pixel formats and exports `uvc_format_by_guid()` for use by UVC drivers/parsers.
- Its important configuration is entirely data-driven in `uvc_fmts[]`; study this file as a canonical GUID-to-fourcc mapping source, and note that unknown GUIDs simply return `NULL`, so callers must supply fallback/error handling.
