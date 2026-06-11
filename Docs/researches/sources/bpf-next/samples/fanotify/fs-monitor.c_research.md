# Research: sources/bpf-next/samples/fanotify/fs-monitor.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/fanotify/fs-monitor.c`
- Purpose: sample monitor for `FAN_FS_ERROR` fanotify events on a filesystem mount.
- Key symbols: compatibility definitions for `FAN_FS_ERROR` and related info structs let it build against older userspace headers; `handle_notifications()` walks `fanotify_event_metadata` and nested info records, decoding error and FID payloads.
- Dependencies/integration: uses `fanotify_init(FAN_CLASS_NOTIF|FAN_REPORT_FID)`, `fanotify_mark(FAN_MARK_FILESYSTEM, FAN_FS_ERROR, ...)`, and raw event parsing.
- Risks/study notes: sample expects exactly `event->mask == FAN_FS_ERROR` and treats anything else as unexpected; `print_fh()` only decodes a couple of file-handle encodings; useful as ABI-study code for variable-length fanotify event records.
