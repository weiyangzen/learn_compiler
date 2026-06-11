# Research: sources/babeltrace/src/lib/trace-ir/resolve-field-xref.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/resolve-field-xref.h`
- Defines the resolver status enum as a thin aliasing layer over common function-status codes and declares `struct bt_resolve_field_xref_context`.
- The context names the four possible root structure field classes the resolver can search: packet context, event common context, event specific context, and event payload.
- Integration role: stream-class and event-class field-class setters build this context to validate selector/length references before schema freeze.
- Study note: the context is intentionally partial; unresolved roots are passed as `NULL`, so resolver behavior depends on which scopes are already installed.
