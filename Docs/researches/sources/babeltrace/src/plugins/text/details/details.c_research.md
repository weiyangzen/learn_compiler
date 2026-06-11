# Research: sources/babeltrace/src/plugins/text/details/details.c

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/details/details.c`
Purpose: lifecycle, configuration, and consume loop for the `sink.text.details` component.

Important symbols/configuration: supported MIP range is `0..1`; params include `color`, `path`, `with-metadata`, `with-data`, `with-time`, `with-trace-name`, `with-stream-class-name`, `with-stream-class-namespace`, `with-stream-name`, `with-uuid`, `with-uid`, and `compact`; `create_details_comp()` allocates maps/buffers; `details_graph_is_configured()` creates the upstream iterator; `details_consume()` pulls messages, formats them with `details_write_message()`, writes/flushed output, and releases messages.

Dependencies: GLib hash tables/strings, Babeltrace2 sink and iterator APIs, parameter validation helpers, and the formatter in `write.c`.

Integration role: orchestrates the details sink as a configurable text renderer with optional metadata emission and output redirection.

Risks: output is flushed after each message, which simplifies incremental output but may hurt throughput; destruction-listener removal is defensive and clears current-thread errors if removal fails; file open/close and iterator setup are failure points; consume path assumes formatter fully owns string-buffer reset behavior.

Study notes: `details_comp` owns both formatting state and object-lifetime tracking tables; this file is the control plane, while `write.c` is the presentation engine.
