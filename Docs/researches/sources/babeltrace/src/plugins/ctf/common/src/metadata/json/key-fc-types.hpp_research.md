# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/key-fc-types.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/key-fc-types.hpp`
Purpose: public declaration for key-type discovery.

Important symbols/configuration:
- `WISE_ENUM_CLASS(KeyFcType, Bool, UInt, SInt)`.
- `using KeyFcTypes = std::unordered_map<const Fc *, KeyFcType>;`
- `keyFcTypes(...)` takes the current scope plus all visible enclosing scope field classes.

Dependencies/integration:
- Depends on `ctf-ir.hpp` field-class model and `bt2c::Logger`.
- Serves as the contract consumed by selector-resolution code.

Risks/study notes:
- API contract explicitly requires absolute field locations and may throw `bt2c::Error` with appended causes.
- The pointer-keyed map implies caller and callee operate on the same in-memory field-class graph.
