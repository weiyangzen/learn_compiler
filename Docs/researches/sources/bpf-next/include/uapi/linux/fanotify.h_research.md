# Research: sources/bpf-next/include/uapi/linux/fanotify.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fanotify.h`
- Purpose: full fanotify UAPI: event masks, init/mark flags, metadata/info record layouts, permission responses, and metadata buffer traversal helpers.
- Important symbols: event bits (`FAN_ACCESS`..`FAN_RENAME`), init/report flags (`FAN_REPORT_*`), mark flags/types, metadata/info structs (`fanotify_event_metadata`, `fanotify_event_info_*`), response structs, and helper macros like `FAN_EVENT_OK`/`FAN_EVENT_NEXT`.
- Dependencies/integration/risk: depends only on `<linux/types.h>` but defines a complex variable-length ABI. Several flags are explicitly deprecated/reserved; userspace must parse `info_type` records defensively and respect `FANOTIFY_METADATA_VERSION`.
