# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/resolve-fcs-with-int-sel.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/resolve-fcs-with-int-sel.cpp`
Purpose: rewrites optionals/variants initially parsed as “with unsigned integer selector” into signed-selector variants when the actual key type is signed; also triggers dynamic-length key validation via `keyFcTypes()`.

Important symbols/configuration:
- `sIntRangeSetFromUIntRangeSet()` converts selector ranges when rewriting.
- `Resolver : FcVisitor` walks and replaces owned child `Fc::UP` nodes using `takeFc()`/`takeElemFc()`.
- `_resolveFc()` is the decision point: keep as-is for non-candidates or `UInt`, rebuild for `SInt`.

Dependencies/integration:
- Consumes `KeyFcTypes` from `keyFcTypes()`.
- Uses factory functions like `createOptionalFc()`, `createVariantFc()`, and option factories from `ctf-ir.hpp`.

Risks:
- Assumes every candidate has an entry in `_mKeyFcTypes`; missing entries would be logic errors.
- Conversion uses static casts from unsigned ranges to signed ranges; correctness depends on prior validation that the selector type is really signed-compatible.
- Pointer-based key map is valid only before tree nodes are replaced; code reads the map before replacing each node.

Study notes:
- This is a “fix-up” pass after parsing but before downstream translation.
- Children are preserved by move; only the wrapper field-class type changes.
