# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-fc-builder.cpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-fc-builder.cpp`
- Purpose: Builds source-side field classes from CTF 2 JSON field-class values and alias references.
- Important symbols: Helpers for role extraction (`uIntFieldRolesOfJsonUIntFc()`), integer range decoding (`intRangeSetFromJsonIntRangeSet()`), integer mappings, `fieldLocOfJsonFc()`, and the `fcFromJson*` family; `Ctf2FcBuilder::buildFcFromJsonVal()`, `addFcAlias()`, `_aliasedFc()`, and composite builders for arrays/structs/optionals/variants.
- Dependencies: Uses JSON helpers (`JsonVal`, `JsonObjVal`, `raw*Val`, location tracking), `json-strings.hpp`, `ctf-ir.hpp` factories, logging/error macros, and `contains`.
- Integration role: This is the metadata parser’s field-class construction engine. It handles scalar creation, recursive composite expansion, alias cloning, and early conversion of JSON selectors/length references into `FieldLoc` and range objects.
- Risks: Static-length BLOB metadata-stream UUID detection is `jsonRoles && jsonRoles->asArray().size() > 0`, which treats any non-empty `roles` array as the UUID role. Optional/variant builders intentionally create unsigned-selector forms first and defer signedness resolution, so type mismatches are not rejected at build time.
- Study notes: Alias references return `clone()`, not shared instances. `null` elements in a JSON field-location path are preserved as `std::nullopt`, which matters for later path normalization.
