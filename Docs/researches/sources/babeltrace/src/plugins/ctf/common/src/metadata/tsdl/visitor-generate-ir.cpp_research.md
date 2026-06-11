# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-generate-ir.cpp

Source group: `group-000032-f52681b60ed6`
Grouped report: `Docs/researches/groups/group-000032-f52681b60ed6_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-generate-ir.cpp`

Purpose: converts the parsed TSDL AST (`ctf_node`) into mutable CTF IR objects (`ctf_trace_class`, stream/event/clock classes, and field classes), while enforcing many semantic and structural rules during construction.

Important symbols/configuration:
- Scope/alias machinery: `ctx_decl_scope`, `ctx_push_scope()`, `ctx_pop_scope()`, `ctx_decl_scope_lookup_*()`, `ctx_decl_scope_register_*()`.
- Attribute bitsets/macros: `_CLOCK_*_SET`, `_INTEGER_*_SET`, `_TRACE_*_SET`, `_STREAM_*_SET`, `_EVENT_*_SET`, plus `_IS_SET`/`_SET` for duplicate/missing-attribute checks.
- Field-class builders: `visit_integer_decl()`, `visit_floating_point_number_decl()`, `visit_string_decl()`, `visit_struct_decl()`, `visit_variant_decl()`, `visit_enum_decl()`, `visit_field_class_declarator()`.
- Top-level entity builders: `visit_env()`, `visit_clock_decl()`, `visit_trace_decl()`, `visit_stream_decl()`, `visit_event_decl()`.
- Finalization pipeline in `ctf_visitor_generate_ir_visit_node()`: update default clock classes, meanings, text array/sequence tagging, alignments, reference resolution, validation, and meaningless-header warnings.

Dependencies:
- AST model and helpers from `ast.hpp`.
- IR/container APIs from `ctf-meta.hpp` and related CTF IR functions (`ctf_field_class_*`, `ctf_trace_class_*`, `ctf_stream_class_*`, `ctf_event_class_*`).
- GLib containers/types (`GHashTable`, `GQuark`, `GString`, `GPtrArray`).
- Logging/cause propagation helpers from `logging.hpp` and `bt2c/logging.hpp`.
- Clock offset normalization from `normalize-clk-offset.hpp`.

Integration role:
- This is the main bridge between metadata parsing and the runtime decoding model used later by item decoding/message iteration.
- It is deliberately ordered: before any root declarations are resolved, `set_trace_byte_order()` extracts `trace.byte_order` so aliases using `native` can be interpreted correctly.
- It also inserts implicit objects when metadata is underspecified, for example implicit default clock classes, implicit stream class ID `0`, or implicit event ID `0` in constrained cases.

Risks:
- Heavy ownership transfer via raw pointers and manual `ctf_field_class_destroy()` makes error paths dense; correctness depends on strict “move then null” discipline.
- Several behaviors are intentionally permissive/heuristic: implicit stream/event IDs, automatic timestamp-to-clock mapping, and quirk handling for missing `stream_id`/clock mappings can hide metadata issues until later validation.
- Enum range mapping uses `ctf_field_class_enum_map_range(enum_decl, label, start.value.u, end.value.u)` even when inputs were parsed as signed; the signedness contract relies on downstream enum/int class behavior not shown here.
- `visit_floating_point_number_decl()` checks `_INTEGER_ALIGN_SET` instead of `_FLOAT_ALIGN_SET` for default alignment fallback, which is suspicious and worth verifying in the full tree.
- `node->visited` gates duplicate handling; repeated or incremental use requires callers to manage/reset AST visitation state correctly.

Study notes:
- Follow `visit_field_class_declarator()` closely: it explains how aliases, pointers, arrays, sequences, and nested declarators compose.
- The `map = clock.<name>.value` parsing path (`get_map_clock_name_value()`) and the automatic timestamp-field mapping logic are the key links from metadata text to clocked event time semantics.
- The root visitor’s pass order is important context for understanding why later decode code can assume resolved field classes and meanings.
