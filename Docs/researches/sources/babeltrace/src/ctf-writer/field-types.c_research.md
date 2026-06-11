# Research: sources/babeltrace/src/ctf-writer/field-types.c

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/field-types.c`
Purpose: this is the core CTF writer field-type subsystem. It defines initialization, validation, mutation, serialization, comparison, copying, freeze behavior, clock-class mapping, and constructors for integer, enum, float, string, struct, variant, array, and sequence types.

Important symbols/configuration:
- Per-type init/destroy/freeze/validate/set-byte-order/copy/compare methods are stored in `bt_ctf_field_type_common_methods`.
- Validation is recursive and type-specific:
  - integer: cannot be signed if mapped to a clock class.
  - enum: container must validate and mapping list must be non-empty.
  - sequence: must have a length field name and valid element type.
  - variant: must have tag name/type, non-overlapping enum tag ranges, and valid child field types.
- Freeze caches alignments and recursively freezes children.
- Serialization emits CTF metadata syntax via `spec.writer.serialize_func`.
- Comparison is recursive across full structure and metadata-affecting attributes.
- Copy routines deep-copy nested types and field-path attachments.
- `bt_ctf_field_type_common_validate_single_clock_class()` enforces that a type tree resolves to at most one mapped clock class.

Dependencies/integration:
- Central dependency hub for clocks, field paths, fields, metadata context, object lifetime, byte-order helpers, identifier validation, and higher-level event/stream validation.
- Event creation and metadata emission rely heavily on these routines behaving consistently before and after freezing.

Risks:
- Visible correctness issues:
  - `bt_ctf_field_type_common_integer_compare()` logs differing mapped clock classes but does not `goto end`, so unequal mapped clocks can compare equal.
  - `bt_ctf_field_type_common_validate_single_clock_class()` calls `bt_ctf_object_put_ref(mapped_clock_class)` on a borrowed pointer in the mismatch path; that refcount action looks wrong.
  - `bt_ctf_field_type_variant_copy_recursive()` copies `GArray *ranges` with `copy_entry->ranges[range_i] = entry->ranges[range_i];`, which treats `GArray *` like a flat array and looks invalid.
- Some setters do not check `frozen` (`array_set_element_field_type`, `sequence_set_element_field_type`, `variant_set_tag_field_type`, path setters), unlike most mutation APIs.
- Variant field resolution via `check_ranges_overlap*()` uses an “overlaps” query mechanism that conflates exact mapping-name match with range overlap; this deserves careful rereading when debugging selection behavior.
- Serialization assumes identifiers/labels may need escaping by prefixing `_`, but only some string content is escaped; metadata-safety edge cases likely exist.

Study notes:
- The object model is split between generic `bt_ctf_field_type_common_*` functions and thin exported wrappers.
- `GQuark` is used heavily for field/mapping names to speed lookup and equality.
- Freezing is both an immutability step and a validation/cache barrier.
- Clock-class mapping is only legal on unsigned integers and becomes a cross-cutting invariant checked at event/stream validation time.
