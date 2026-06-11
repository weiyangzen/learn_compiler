# Research: sources/bpf-next/samples/watch_queue/watch_test.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/watch_queue/watch_test.c`
- Purpose: demonstrates the watch queue notification pipe API by subscribing to keyring change notifications and decoding records read from the pipe.
- Important symbols: `keyctl_watch_key()` syscall wrapper; `consumer()` parses variable-length `watch_notification` records and dispatches to `saw_key_change()`; static `filter` subscribes to all key notification subtypes.
- Dependencies/integration: depends on `pipe2(..., O_NOTIFICATION_PIPE)`, watch queue ioctls, and `KEYCTL_WATCH_KEY`. Registers watches on both session and user keyrings.
- Risks/study notes: read buffer is fixed at 433 bytes and parser copies at most 128 bytes per notification header decode, matching expected record-size constraints. Runtime requires kernel watch_queue support and key retention features; otherwise setup ioctls/syscalls fail immediately.
