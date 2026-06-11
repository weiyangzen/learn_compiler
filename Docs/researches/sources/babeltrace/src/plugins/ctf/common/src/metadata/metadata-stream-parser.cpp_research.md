# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser.cpp`
Purpose: shared metadata-parser infrastructure plus the major CTF IR -> libbabeltrace2 trace IR translation logic.

Important symbols/configuration:
- `FcFinder` resolves field classes from a `FieldLoc` with current variant-option context.
- `DependentFcSavedKeyValIndexSetter` and `SavedKeyValIndexesSetter` assign per-dependent saved-key slots and back-link key field classes; this supports runtime decoding of dependent fields.
- `filterKnownUserAttrs*()` strips BT/LTTng attributes that become dedicated trace IR properties.
- `LibFcFromFcTranslator` converts internal `Fc` trees to libbabeltrace2 field classes, with MIP-aware handling for dynamic arrays/optionals/variants and field locations.
- `LibTraceClsFromTraceClsTranslator` converts `TraceCls`, `DataStreamCls`, `EventRecordCls`, and `ClkCls` to libbabeltrace2 objects.
- `MetadataStreamParser::_finalizeTraceCls()` is the post-parse pipeline: saved-key indexing, clock adjustment/normalization, optional lib translation.

Dependencies/integration:
- Deeply depends on `ctf-ir.hpp`, libbabeltrace2 C++ wrappers, `normalize-clk-offset.hpp`, user-attribute JSON constants, and MIP version from `SelfComponent`.
- This is the central bridge from parser-specific CTF IR construction into the runtime trace model used by the plugin/component.

Risks:
- Dynamic-field translation behavior differs sharply between MIP 0 and MIP 1+: MIP 0 uses a single translated key field class, MIP 1+ uses field locations and may drop them for unsupported scopes.
- Some field classes deliberately have no lib translation, notably unsigned integers with roles; downstream logic must tolerate missing `libCls()`.
- Pointer/set bookkeeping (`Fc*`, `ClkCls*`) assumes object lifetimes remain stable after finalization.

Study notes:
- If studying dependent fields, read `setSavedKeyValIndexes()` and `_finishTranslateDynFc()` together.
- The translator is selective: internal IR can represent more than libbabeltrace2 can express directly, especially around packet/header-scoped dependencies and role-bearing fields.
