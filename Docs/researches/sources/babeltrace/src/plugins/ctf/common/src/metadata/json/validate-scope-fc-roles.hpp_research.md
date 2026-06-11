# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/validate-scope-fc-roles.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/validate-scope-fc-roles.hpp`
Purpose: declaration for scope-specific role validation.

Important symbols/configuration:
- `validateScopeFcRoles(const Fc&, const UIntFieldRoles&, bool allowMetadataStreamUuidRole, ...)`.

Dependencies/integration:
- Part of the JSON metadata validation pipeline after a scope field class exists as CTF IR.

Risks/study notes:
- Contract emphasizes that failures are reported as invalid field classes, not just invalid roles.
