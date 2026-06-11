# Research: sources/babeltrace/src/plugins/text/details/obj-lifetime-mgmt.c

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/details/obj-lifetime-mgmt.c`
Purpose: manages weak-reference bookkeeping for metadata-print suppression and per-trace unique IDs in the details sink.

Important symbols/configuration: destruction listeners remove dead trace classes/traces from component hash tables; `borrow_trace_class_meta()` lazily creates per-trace-class metadata state and registers the listener; `details_need_to_write_*()` and `details_did_write_*()` implement “print metadata once” semantics; `details_trace_unique_id()` lazily assigns increasing IDs via `next_unique_trace_id`.

Dependencies: Babeltrace2 destruction-listener APIs, GLib hash tables, `details.h`, and `write.h`.

Integration role: supports `write.c` by deciding whether a trace class/stream class/event class should be rendered again and by providing stable follow-tag IDs for data messages.

Risks: listener-registration failure leaves metadata untracked; unique IDs are process/component-local and monotonically increasing, so they are useful for readability only; functions assert expected configuration (`with_meta`) in several places.

Study notes: this file explains why `write.c` can cheaply avoid reprinting metadata and still tag streams consistently across messages.
