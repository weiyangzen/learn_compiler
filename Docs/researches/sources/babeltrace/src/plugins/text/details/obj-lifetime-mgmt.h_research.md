# Research: sources/babeltrace/src/plugins/text/details/obj-lifetime-mgmt.h

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/details/obj-lifetime-mgmt.h`
Purpose: declares metadata-print tracking and trace-ID allocation helpers for the details sink.

Important symbols/configuration: `details_need_to_write_meta_object()`, `details_did_write_meta_object()`, `details_need_to_write_trace_class()`, `details_did_write_trace_class()`, `details_trace_unique_id()`.

Dependencies: GLib, Babeltrace2, booleans, and `write.h`.

Integration role: narrow interface between presentation code and lifetime/bookkeeping logic.

Risks: callers must respect the preconditions implied by `with_meta` and valid trace/trace-class pointers.

Study notes: use this header to map the metadata emission policy before diving into `try_write_meta()`.
