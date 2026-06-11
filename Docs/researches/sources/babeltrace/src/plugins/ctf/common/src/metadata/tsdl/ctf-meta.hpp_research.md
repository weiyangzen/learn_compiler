# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta.hpp`
Core legacy CTF metadata model: it defines enums for field types/meanings/scopes/encodings, structs for clocks, field classes, event/stream/trace classes, field paths, and many inline constructors/destructors/accessors/copy helpers. Important details include `is_translated`, `in_ir`, weak IR back-pointers (`ir_fc`, `ir_sc`, `ir_ec`, `ir_cc`), original-vs-translated names in `ctf_named_field_class`, path storage with `GArray`, and extensive GLib ownership rules. This file is the backbone of the TSDL pipeline; main risks/study points are manual memory management, deep-copy behavior, dependence on original names for resolution, and numerous inline utilities that encode semantic invariants rather than just storage.
