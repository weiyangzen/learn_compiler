# Research: sources/babeltrace/src/lib/graph/message/event.h

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/message/event.h`
Purpose: declares the concrete event-message layout and lifecycle hooks used by the pool system. Important symbols are `struct bt_message_event { parent, event, default_cs; }` plus `bt_message_event_new()`, `bt_message_event_recycle()`, and `bt_message_event_destroy()`. Integration role: this is the private ABI between generic message handling, logging formatters, and graph pool allocators; risk is that any field-order or ownership change must stay aligned with `event.c` and log-formatting code.
