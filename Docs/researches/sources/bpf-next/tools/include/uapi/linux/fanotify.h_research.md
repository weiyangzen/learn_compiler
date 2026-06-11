# Research: sources/bpf-next/tools/include/uapi/linux/fanotify.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/fanotify.h`
Purpose: full UAPI for fanotify event classes, mark management, event metadata, info records, and permission responses. Important symbols include the large event/flag sets (`FAN_ACCESS`, `FAN_REPORT_*`, `FAN_MARK_*`), `struct fanotify_event_metadata`, variable-length info record structs, response structs, and helper macros like `FAN_EVENT_NEXT`/`FAN_EVENT_OK`; it depends on `linux/types.h`. Integration role: this header defines both initialization/mark configuration and the runtime event buffer format read from fanotify fds. Risks/study notes: many flags have dependency rules documented only in comments, buffer parsing is length-driven, and forward-compatible consumers must walk variable-length records rather than assuming a fixed payload shape.
