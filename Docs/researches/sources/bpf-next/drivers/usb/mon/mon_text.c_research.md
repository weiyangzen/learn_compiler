# Research: sources/bpf-next/drivers/usb/mon/mon_text.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mon/mon_text.c`
- Purpose: text-format usbmon frontend, maintaining per-open event queues and rendering human-readable USB traffic lines.
- Important symbols: `struct mon_event_text` captures a bounded snapshot of URB metadata, setup bytes, ISO descriptors, and first `DATA_MAX` bytes of payload; `struct mon_reader_text` owns event queue, slab cache, wait queue, and print buffer; `mon_text_event` enqueues events from monitor callbacks; `mon_text_read_t`/`mon_text_read_u` emit the two text formats.
- Dependencies/integration: registers per-bus debugfs files (`%dt`, `%du`, `%ds`), depends on `mon_reader_add/del`, slab caches, wait queues, `debugfs`, and USB URB metadata.
- Risks/study notes: capture is intentionally lossy and bounded (`EVENT_MAX`, `DATA_MAX`, `ISODESC_MAX`); producers run under bus lock and may be called in interrupt context, so allocations use `GFP_ATOMIC`; formatting is staged through an internal print buffer to support partial reads.
