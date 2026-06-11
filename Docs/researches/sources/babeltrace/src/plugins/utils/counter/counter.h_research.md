# Research: sources/babeltrace/src/plugins/utils/counter/counter.h

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/plugins/utils/counter/counter.h`
- Purpose: declares the counter sink’s private state and exported lifecycle hooks.
- Important symbols/config: `struct counter` holds upstream iterator, per-message-type counters, periodic-print state (`last_printed_total`, `at`, `step`), `hide_zero`, logging level, and self-component pointer.
- Dependencies: GLib, Babeltrace public headers, C ABI compatibility guards.
- Integration role: shared contract between plugin registration and `counter.c`.
- Risks: state layout is public within the plugin subtree, so internal coupling is tight; no encapsulation around counter fields.
- Study notes: message categories here mirror the `switch` in `counter_consume()`, so header and implementation must stay synchronized when new tracked types are added.
