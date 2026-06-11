# Research: sources/babeltrace/src/lib/trace-ir/resolve-field-path.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/resolve-field-path.c`
- Resolves schema cross-references by walking field-class graphs and constructing `bt_field_path` objects, then validating source-to-target relationships against structural rules.
- Important symbols: `find_field_class_recursive()`, `find_field_class_in_ctx()`, `resolve_field_path()`, and `bt_resolve_field_paths()`. The resolver handles option selector fields, dynamic-array length fields, and variant selector fields, then recurses through child schemas.
- Dependencies are field-class/path internals, object refs, and `bt_resolve_field_xref_context` root scopes. Integration role is essential for stream/event field-class setters before those schemas are frozen.
- Risks/study notes: several validation loops increment `src_i`/`tgt_i` both in the `for` clause and again inside the body, which appears to skip every other path item; `lca_to_target_has_struct_fc_only()` also compares `src_i != tgt_i`, a condition that is never true under the current loop shape, suggesting fragile or incorrect LCA validation.
