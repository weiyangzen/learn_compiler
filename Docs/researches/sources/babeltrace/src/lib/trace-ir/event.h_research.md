# Research: sources/babeltrace/src/lib/trace-ir/event.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/event.h`
- Declares `struct bt_event`: object header, owned class/stream/optional packet refs, three optional structure fields, and a `frozen` flag.
- Inline helpers `bt_event_reset()` and `bt_event_recycle()` encode the pool-safe ref-drop order: stream/packet refs are released during reset, but the class ref is kept until after recycling because the pool lives on the class.
- Dev-mode helpers also unfreeze and reset child fields before reuse (`_bt_event_reset_dev_mode`), while production macros collapse to no-ops.
- Study note: this header captures the object-pool contract for events; any future permanent refs added to `struct bt_event` would need matching logic in reset/recycle.
