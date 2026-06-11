# Research: sources/babeltrace/include/babeltrace2-ctf-writer/visitor.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/visitor.h`
Purpose: visitor API for traversing legacy CTF IR hierarchies. Important symbols: opaque `bt_ctf_visitor_object`, `enum bt_ctf_visitor_object_type`, callback type `bt_ctf_visitor`, and accessors `bt_ctf_visitor_object_get_type()` / `get_object()`. Dependencies: none directly shown, but concepts reference trace and stream class visitor entry points not present in this subset. Integration role: abstraction for hierarchy traversal without exposing container internals. Risks/study notes: wrapper objects are explicitly non-refcounted, while wrapped objects are borrowed; that distinction is a likely misuse point.
