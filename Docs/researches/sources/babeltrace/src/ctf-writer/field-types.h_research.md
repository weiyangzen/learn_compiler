# Research: sources/babeltrace/src/ctf-writer/field-types.h

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/field-types.h`
- Purpose: internal schema backbone for CTF writer/common field types. It defines the shared base `bt_ctf_field_type_common`, per-kind layouts (integer, enum, float, struct, variant, array, sequence, string), and the method table used for freeze/validate/byte-order/copy/compare dispatch.
- Important symbols: `bt_ctf_field_type_common_methods`; `spec.writer.serialize_func` embedded in the base for writer-specific behavior; `BT_CTF_FIELD_TYPE_COMMON_STRUCTURE_FIELD_AT_INDEX` and `...VARIANT_CHOICE_AT_INDEX` for typed GLib array access; recursive APIs for initialize/destroy/validate/freeze/compare and for resolving sequence length / variant tag paths.
- Dependencies and role: depends on GLib containers/quarks, `object.h` refcounting, `clock-class.h`, `writer.h` metadata serialization context, and `field-path`-style relationships via setter/borrow APIs. `fields.c`, `resolve.c`, and stream/event validation use this surface heavily.
- Risks/study notes: invariants matter: `valid => frozen`, nested valid types are also frozen; integer types can carry `mapped_clock_class`, which later drives timestamp propagation; variant/sequence correctness depends on resolved `tag_ft`/`tag_field_path` or `length_field_path`; the `void *` writer hook is type-unsafe and relies on consistent casting.
