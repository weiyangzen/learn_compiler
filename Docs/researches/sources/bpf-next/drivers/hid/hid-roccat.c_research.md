# Research: sources/bpf-next/drivers/hid/hid-roccat.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat.c`
- Purpose: shared Roccat char-device transport for “special events” that cannot be reconstructed from plain HID input; exposes one device per HID instance with per-reader cursors over a shared circular buffer.
- Key pieces: `struct roccat_device`, `struct roccat_reader`, `roccat_read/poll/open/release/ioctl`, exported `roccat_report_event()`, `roccat_connect()`, `roccat_disconnect()`, `ROCCAT_CBUF_SIZE`, `ROCCATIOCGREPSIZE`.
- Dependencies/integration: built on `cdev`, wait queues, mutexes, HID power/open/close helpers, and `linux/hid-roccat.h`; intended as an auxiliary ABI that other Roccat HID drivers call via the exported symbols.
- Risks/study notes: `roccat_report_event()` is documented as interrupt-context but takes mutexes, which is a major context-safety concern; it also dereferences `devices[minor]` without local locking/null checks. Reads can truncate reports and discard the remainder, and slow readers intentionally lose old events when the ring wraps.
