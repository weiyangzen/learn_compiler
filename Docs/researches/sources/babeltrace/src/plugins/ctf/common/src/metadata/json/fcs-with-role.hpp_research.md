# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/fcs-with-role.hpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/fcs-with-role.hpp`
- Purpose: Declares the role-finder utility for field-class trees.
- Important symbols: `fcsWithRole(const Fc&, const UIntFieldRoles&, bool)`.
- Dependencies: Only depends on `../ctf-ir.hpp` and `<unordered_set>`.
- Integration role: Small helper API used by parser-side validators to keep role-scanning logic out of validation code.
- Risks: The return type exposes raw `const Fc*` identity; callers must ensure the underlying IR tree outlives the result set.
- Study notes: The boolean flag is specifically for the metadata-stream UUID role on static-length BLOBs; it is not a generic “include all non-integer roles” switch.
