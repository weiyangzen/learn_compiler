# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/utils.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/utils.cpp`
Purpose: small JSON/field-location helpers.

Important symbols/configuration:
- `bt2ValueOfObj()` extracts a JSON object property and converts it to `bt2::MapValue`.
- `absFieldLocStr()` formats an absolute field location as `[scope, \`a\`, \`b\`]`.

Dependencies/integration:
- Used by error-reporting paths in field-location validation/resolution.
- Bridges JSON representation (`bt2c::JsonObjVal`) to libbabeltrace value objects.

Risks/study notes:
- `absFieldLocStr()` asserts `fieldLoc.origin()` and each item’s presence; callers must only pass absolute field locations.
