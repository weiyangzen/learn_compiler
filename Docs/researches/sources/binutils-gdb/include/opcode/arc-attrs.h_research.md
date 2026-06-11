# Research: sources/binutils-gdb/include/opcode/arc-attrs.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/opcode/arc-attrs.h`
- Purpose: data-table header that instantiates ARC feature and conflict lists, likely through macro-controlled symbol naming.
- Important symbols/config: `FEATURE_LIST_NAME` macro indirection, inline definition of `const struct feature_type { ... } FEATURE_LIST_NAME[]`, and `CONFLICT_LIST[]` containing incompatible feature bit combinations.
- Dependencies/integration: assumes external feature constants like `BTSCN`, `ARC_OPCODE_ARCALL`, etc. and is meant to be included in a context that wants concrete feature tables, not just declarations.
- Risks: defining actual objects in a header can cause multiple-definition problems unless inclusion discipline is strict; macro-renamable symbol names reduce collisions but also make call sites harder to trace.
- Study notes: this is a code-generation style header. The inclusion context matters as much as the contents.
