# Research: sources/babeltrace/src/plugins/text/details/write.c

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/details/write.c`
Purpose: full text-rendering engine for the details sink, covering metadata objects, live message data, nested values/fields, colors, sorting, and formatting.

Important symbols/configuration: formatting helpers (`format_uint`, `format_int`, indentation writers, property writers); metadata renderers for field classes, clock classes, traces, stream classes, and event classes; `try_write_meta()` emits trace/stream/event class definitions once per component lifetime; message writers handle event, stream begin/end, packet begin/end, discarded items, and iterator inactivity; `details_write_message()` dispatches by `bt_message_get_type()` and prepends separating blank lines when appropriate.

Dependencies: heavy use of Babeltrace2 reflection APIs across values, fields, field classes, traces, streams, packets, clocks, and messages; GLib arrays/ptr arrays/strings; lifetime helpers; color helpers; common formatting utilities.

Integration role: core user-visible behavior of `sink.text.details`; it translates trace IR plus message data into a readable, optionally colorized textual form with MIP-aware handling of field paths vs field locations.

Risks: many unsupported enum/type cases call `bt_common_abort()`, so malformed or newly added IR kinds will hard-fail; repeated sorting/allocation of temporary arrays improves deterministic output but adds overhead; `sprintf` is used into fixed buffers with format-controlled content; metadata and data formatting paths are intertwined, so config changes like `compact` affect multiple behaviors.

Study notes: this file is best read in layers: primitive writers, field/value printers, metadata writers, then per-message writers. The MIP 0 vs 1 branching around field paths/locations mirrors the copy code in the debug-info plugin.
