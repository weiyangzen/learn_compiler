# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/normalize-field-locs.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/normalize-field-locs.cpp`
Purpose: rewrites relative field locations inside one scope field class into absolute `FieldLoc`s.

Important symbols/configuration:
- `Normalizer : FcVisitor` mutates field classes in place.
- `_mMemberNames` is a stack of currently visited struct member names, used as the anchor for relative paths.
- `_normalizeFieldLoc()` collapses internal `parent` items and prepends the current scope/member prefix.

Dependencies/integration:
- Uses mutable `FcVisitor`, `createFieldLoc()`, `FieldLoc`, and logging macros.
- Intended as a preprocessing step before stricter validation such as `keyFcTypes()`.

Risks:
- It normalizes syntax only; it does not prove the resulting absolute path points to a valid key.
- Arrays/variants are traversed but only struct-member names contribute to path anchoring, which is deliberate and easy to misread.
- Too many leading parent items throw.

Study notes:
- Relative path normalization mirrors filesystem path cleanup, but only struct members become path items.
- Variant option names are not part of field locations.
