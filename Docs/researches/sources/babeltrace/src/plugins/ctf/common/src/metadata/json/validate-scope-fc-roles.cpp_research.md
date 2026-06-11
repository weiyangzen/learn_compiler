# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/validate-scope-fc-roles.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/validate-scope-fc-roles.cpp`
Purpose: validates that field roles attached to unsigned integer fields and static BLOB metadata UUID roles are allowed within the current scope.

Important symbols/configuration:
- `validScopeNamesForRole()` and `uIntFcRoleJsonStr()` encode role-to-scope and role-to-JSON-name mappings.
- `Validator : ConstFcVisitor` recursively checks all contained field classes.
- `_validateUIntFc()` rejects roles outside the provided `allowedRoles` set.

Dependencies/integration:
- Depends on `UIntFieldRole`, `UIntFieldRoles`, field-class visitor interfaces, and `jsonstr::*`.
- Used after parsing/building a scope field class to enforce placement rules not expressible in generic JSON schema.

Risks:
- Role tables must stay synchronized with the enum and parser expectations.
- Validation is purely scope-based; it does not check deeper semantic consistency beyond allowed placement.

Study notes:
- Packet-header-only handling for `metadata-stream-uuid` is separate from integer role validation.
- The visitor traverses optionals/variants/arrays transparently; roles are local to the actual integer/BLOB nodes.
