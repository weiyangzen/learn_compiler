# Research: sources/babeltrace/src/ctf-writer/validation.h

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/ctf-writer/validation.h`
- Purpose: defines validation flags, validation output container, and the public interface for class-type validation/replacement/cleanup.
- Important symbols: `bt_ctf_validation_flag_copy_field_type_func`, `enum bt_ctf_validation_flag`, `struct bt_ctf_validation_output`, `bt_ctf_validate_class_types()`, `bt_ctf_validation_replace_types()`, `bt_ctf_validation_output_put_types()`.
- Dependencies: forward declarations for trace/stream/event/field types and private values.
- Integration role: the API contract consumed primarily by `trace.c` to validate trace/stream/event field types in stages.
- Risks: the API depends on callers accurately passing existing validity flags; wrong flags can skip needed validation or copying.
- Study notes: read the comments closely; they define who owns field types before and after replacement, which is essential to understanding the `MOVE_REF` usage in the implementation.
