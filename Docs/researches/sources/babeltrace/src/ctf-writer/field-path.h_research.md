# Research: sources/babeltrace/src/ctf-writer/field-path.h

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/field-path.h`
Purpose: declares the field-path representation and accessors.

Important symbols/configuration:
- `struct bt_ctf_field_path` has `root` scope and `indexes` (`GArray<int>`).
- Comment explains index semantics, including `-1` meaning “current array/sequence element”.

Dependencies/integration:
- Imported by field-type code to attach resolved tag/length references.
- Depends on common/public field-type scope enums and object base.

Risks:
- Publicly visible internal layout again allows mutation outside helper functions.
- Signed `int` indexes are semantically overloaded (`-1` sentinel plus non-negative positions).

Study notes:
- The combination of root scope + path indexes is enough to resolve relative references in CTF compound types.
