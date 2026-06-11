# Research: sources/babeltrace/src/lib/trace-ir/resolve-field-path.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/resolve-field-path.h`
- Thin declaration header exposing `bt_resolve_field_paths()`.
- Depends only on `resolve-field-xref.h` and GLib headers; it is the public internal entry point used by stream/event/field-class setup code.
- Study note: all real behavior lives in `resolve-field-path.c`; this header exists mainly to decouple schema setters from resolver implementation details.
