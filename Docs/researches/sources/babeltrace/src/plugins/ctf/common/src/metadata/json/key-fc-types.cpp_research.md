# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/key-fc-types.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/key-fc-types.cpp`
Purpose: computes and validates the effective key field class type for every dependent field class in a scope, where “dependent” means dynamic-length arrays/strings/blobs and optionals/variants with selectors.

Important symbols/configuration:
- `KeyFcTypesFinder : ConstFcVisitor` walks the CTF IR field-class tree.
- `_Ctx` carries the currently available scope root field classes (`pktHeaderFc`, `pktCtxFc`, etc.).
- `_mKeyFcTypes` maps `const Fc *` to `KeyFcType`.
- `_mCompoundFcIndexes` tracks traversal context for arrays/optionals/variants so field-location lookup follows the active branch only.

Dependencies/integration:
- Relies on `FieldLoc`, `Fc` hierarchy, `ConstFcVisitor`, `KeyFcType`, `absFieldLocStr()`, and `scopeStr()`.
- Called by `resolveFcsWithIntSel()` to decide whether uint-selector field classes must be rewritten as signed-selector ones.
- Enforces absolute, reachable field locations across scope ordering rules.

Risks:
- Heavy pointer-identity usage (`const Fc *`) means callers must not invalidate the tree during lookup.
- Variant traversal semantics are subtle: current-option filtering is required to avoid ambiguous matches.
- Signed optional/variant types are intentionally impossible “at this point”; unexpected appearance aborts.

Study notes:
- `_findKeyFcs()` is the core algorithm: it resolves a field location to one or more key field classes, stopping before the dependent field itself.
- Dynamic-length dependencies are restricted to `UInt`; optional/variant selectors may be `Bool`, `UInt`, or `SInt` depending on representation.
