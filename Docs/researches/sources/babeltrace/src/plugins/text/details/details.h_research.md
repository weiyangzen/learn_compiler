# Research: sources/babeltrace/src/plugins/text/details/details.h

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/details/details.h`
Purpose: shared data structures and public function declarations for the details sink.

Important symbols/configuration: `details_trace_class_meta` records which stream/event classes were already printed for a trace class plus its destruction-listener ID; `details_trace` associates traces with component-local unique IDs; `details_comp` stores config flags, output stream, metadata and trace maps, message iterator, and output buffer.

Dependencies: GLib, Babeltrace2, stdio, and standard booleans.

Integration role: state contract shared by initialization, object-lifetime management, and writing code.

Risks: the weak-key ownership model requires listeners to keep `meta` and `traces` consistent; comments note assumptions about immutability of trace-class contents.

Study notes: reading this header first makes `obj-lifetime-mgmt.c` and `write.c` much easier to follow.
