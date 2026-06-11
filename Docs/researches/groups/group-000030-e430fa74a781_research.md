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

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/normalize-field-locs.hpp`
Purpose: declaration for field-location normalization.

Important symbols/configuration:
- `normalizeFieldLocs(Fc& scopeFc, Scope scope, const bt2c::Logger&)`.

Dependencies/integration:
- Works on mutable CTF IR scope field classes before later validation/resolution passes.

Risks/study notes:
- Header explicitly warns normalized locations may still be semantically invalid.
- Error model matches the rest of the JSON metadata pipeline: append causes, then throw `bt2c::Error`.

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

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/resolve-fcs-with-int-sel.hpp`
Purpose: declaration for the selector-type resolution pass.

Important symbols/configuration:
- `resolveFcsWithIntSel(...)` mirrors `keyFcTypes()`’s contextual arguments.

Dependencies/integration:
- Intended after field-location normalization and before translation to libbabeltrace2 field classes.

Risks/study notes:
- Header documents that dynamic-length validation is bundled into this pass through `keyFcTypes()` preconditions.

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

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/utils.hpp`
Purpose: shared inline helpers for JSON metadata parsing.

Important symbols/configuration:
- `attrsOfObj()`, `optStrOfObj()`, `rawIntValFromJsonIntVal()`, `scopeStr()`, `absFieldLocStr()`.
- `scopeStr()` centralizes human-readable scope names used across diagnostics.

Dependencies/integration:
- Included broadly across JSON parsing/validation code.
- Ties together JSON constants (`jsonstr::*`), CTF IR `Scope`, and libbabeltrace value wrappers.

Risks/study notes:
- `rawIntValFromJsonIntVal()` is lossy if caller chooses a too-small `ValT`; no range checking.
- `scopeStr()` aborts on unknown enum values, so enum evolution requires updates here.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/val-req.cpp`
Purpose: main schema/semantic validator for CTF 2 JSON fragments and field classes, built as a large composition of `bt2c::JsonValReq` subclasses.

Important symbols/configuration:
- Scalar/value validators: `AlignValReq`, `ByteOrderValReq`, `BitOrderValReq`, `UuidValReq`, `FieldLocValReq`, `TraceEnvValReq`, `ExtValReq`, `RolesValReq`, `ClkClsOriginValReq`.
- Field-class validators: `FcValReq` base plus concrete validators for bit arrays, integers, strings, blobs, structs, arrays, optionals, variants.
- Recursive composition: `AnyFullBlownFcValReq` plus `AnyFcValReqWrapper` supports nested field classes and alias references.
- Fragment validators: `PreambleFragmentValReq`, `FcAliasFragmentValReq`, `TraceClsFragmentValReq`, `ClkClsFragmentValReq`, `DataStreamClsFragmentValReq`, `EventRecordClsFragmentValReq`.
- Top-level dispatcher: `internal::Ctf2JsonAnyFragmentValReqImpl`.

Dependencies/integration:
- Built on `bt2c::JsonValReq`/`JsonObjValReq`/`JsonArrayValReq`.
- Uses `jsonstr::*` constants extensively as the effective schema.
- Feeds the CTF 2 metadata-stream parser by validating fragment structure before IR construction.

Risks:
- Very large hand-written schema surface; adding new fragment or field-class types requires updating type dispatch tables and property requirements in multiple places.
- Some checks are intentionally deferred: key-field validity, relative field locations, field roles, and variant-option range overlap are not fully validated here.
- `ClkOriginObjValReq::shared()` appears to construct `ClkOffsetValReq` instead of `ClkOriginObjValReq`; if not a transcription artifact elsewhere, that is a likely bug.

Study notes:
- This file is the authoritative JSON contract for supported CTF 2 metadata.
- Error handling is layered carefully so failures report both local property issues and enclosing object type context.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/val-req.hpp`
Purpose: public declarations for reusable CTF 2 JSON validators.

Important symbols/configuration:
- `Ctf2JsonIntRangeValReq<JsonIntValReqT>` validates 2-element ranges with mixed signed/unsigned ordering rules.
- `Ctf2JsonIntRangeSetValReqBase<JsonIntValReqT>` validates non-empty arrays of ranges.
- `Ctf2JsonAnyFragmentValReq` is the external top-level fragment validator with PIMPL.

Dependencies/integration:
- Used by `val-req.cpp` and presumably higher-level CTF 2 parsing entry points.
- Builds on `bt2c::JsonValReq` and `bt2c::Error`.

Risks/study notes:
- The range truth table is important: mixed signed/unsigned bounds are legal in some cases and rejected in others.
- Header documents the deliberate validation gaps that later passes must fill.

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

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/validate-scope-fc-roles.hpp`
Purpose: declaration for scope-specific role validation.

Important symbols/configuration:
- `validateScopeFcRoles(const Fc&, const UIntFieldRoles&, bool allowMetadataStreamUuidRole, ...)`.

Dependencies/integration:
- Part of the JSON metadata validation pipeline after a scope field class exists as CTF IR.

Risks/study notes:
- Contract emphasizes that failures are reported as invalid field classes, not just invalid roles.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser-utils.cpp`
Purpose: version dispatch and parser factory helpers for metadata streams.

Important symbols/configuration:
- `getMetadataStreamMajorVersion()` treats leading byte `30` (record separator) as CTF 2, otherwise CTF 1.
- `createMetadataStreamParser(...)` overloads choose `Ctf1MetadataStreamParser` or `Ctf2MetadataStreamParser`.
- `parseMetadataStream(...)` uses static one-shot parse helpers on the concrete parsers.

Dependencies/integration:
- Depends on both CTF 1 TSDL and CTF 2 JSON parser implementations.
- Centralizes version selection for callers that only have raw metadata bytes.

Risks:
- Version sniffing is intentionally minimal; malformed or empty buffers are only guarded by `BT_ASSERT(buffer.data())` in the version helper.
- The “starts with RS” heuristic is a protocol contract; any alternate framing would require changing this function.

Study notes:
- Factory and one-shot parse paths are both provided, which hints at support for incremental parsing as well as convenience parsing.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser-utils.hpp`
Purpose: public declarations for metadata-parser version detection and parser construction.

Important symbols/configuration:
- Declares overloads based on explicit version or raw buffer.
- Declares `parseMetadataStream(...)` returning `MetadataStreamParser::ParseRet`.

Dependencies/integration:
- Used by code that does not want direct knowledge of CTF 1 vs CTF 2 parser classes.

Risks/study notes:
- Header documentation ties version detection directly to the first byte of the buffer for buffer-based overloads.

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

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser.hpp`
Purpose: abstract base API for incremental metadata-stream parsers.

Important symbols/configuration:
- `MetadataStreamMajorVersion { V1, V2 }`.
- `MetadataStreamParser::ParseRet` bundles `traceCls`, metadata UUID, and version.
- `parseSection()` calls subclass `_parseSection()` then `_finalizeTraceCls()`.
- Protected state: `_mTraceCls`, `_mMetadataStreamUuid`, `_selfComp()`.

Dependencies/integration:
- Shared by CTF 1 and CTF 2 concrete parsers.
- Couples parser behavior to `ClkClsCfg` and optional `bt2::SelfComponent` for final lib translation.

Risks/study notes:
- Finalization is not optional; subclass parsers only build/update CTF IR, while base class handles the important normalization/translation steps afterward.
- `_mAdjustedClkClasses` prevents repeated clock adjustments across incremental sections.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/normalize-clk-offset.cpp`
Purpose: canonicalizes clock offsets so `offsetCycles < freq`, carrying whole seconds into `offsetSeconds`.

Important symbols/configuration:
- `normalizeClkOffset(long long, unsigned long long, unsigned long long) -> std::pair<...>`.

Dependencies/integration:
- Used during metadata finalization after applying configured clock offsets.

Risks/study notes:
- No guard for `freq == 0`; callers must guarantee a valid clock frequency.
- Only handles overflow from cycles to seconds, not negative-cycle representations.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/normalize-clk-offset.hpp`
Purpose: declaration for clock-offset normalization helper.

Important symbols/configuration:
- Single free function returning normalized seconds/cycles pair.

Dependencies/integration:
- Utility-level include for parser finalization code.

Risks/study notes:
- Contract is intentionally small; semantics are defined entirely by the comment and implementation.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ast.hpp`
Purpose: AST definitions and helper utilities for the legacy TSDL/CTF 1 parser pipeline.

Important symbols/configuration:
- Large `ctf_node` tagged union representing all parsed TSDL constructs.
- Enums `node_type`, `ctf_unary`, `ctf_unary_link`, `ctf_typedec`, `ctf_typespec` with `format_as()` helpers for logging/formatting.
- `ctf_visitor_generate_ir` context struct owns original CTF IR generation state.
- Helpers `ctf_ast_concatenate_unary_strings()` and `ctf_ast_get_unary_uuid()` extract common semantic forms from unary-expression lists.

Dependencies/integration:
- Depends on GLib lists/strings, old CTF meta structures, and visitors that perform semantic checks and original IR generation.
- This file underpins `ctf-1-metadata-stream-parser.cpp`’s legacy parsing path.

Risks:
- C-style tagged union plus manual list management is error-prone and lifetime-sensitive.
- Incremental parsing behavior is encoded via `visited` flags and visitor conventions, not type-safe ownership.
- Many helper APIs use raw pointers and integer error codes rather than exceptions.

Study notes:
- The AST is designed for the original TSDL parser, not the newer C++ IR style; expect impedance mismatch.
- `EINCOMPLETE` is a parser-specific sentinel used by the incremental metadata append flow.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-1-metadata-stream-parser.cpp`
Purpose: concrete parser for CTF 1/TSDL metadata streams, translating the legacy parser/original CTF IR into the newer internal CTF IR used elsewhere.

Important symbols/configuration:
- Conversion helpers map old IR enums to new enums: `dispBaseFromIrDispBase()`, `byteOrderFromOrigByteOrder()`, `roleFromOrigMeaning()`, `rolesFromOrigIntFc()`.
- `fcFromOrigFc(...)` overloads translate legacy integer/enum/float/struct/array/sequence/variant field classes.
- `_fieldLocFromOrigFieldPath()` converts old field paths to new `FieldLoc`; variant option names are intentionally skipped.
- `_parseSection()` decodes text, appends into the TSDL scanner/AST, runs semantic checks, generates original CTF IR, then calls `_tryTranslate()`.
- `_translateTraceCls()`, `_tryTranslateDataStreamCls()`, `_tryTranslateEventRecordCls()`, `_clkClsFromOrigClkCls()` progressively mirror legacy objects into the new internal IR.
- Static `parse()` provides a one-shot entry point.

Dependencies/integration:
- Uses scanner/generator utilities from the TSDL stack, stream decoder, old CTF IR structs, and the shared `MetadataStreamParser` base.
- Produces the same internal `TraceCls` model that the rest of the metadata pipeline finalizes and translates to libbabeltrace2.

Risks:
- Translation depends on legacy `is_translated` flags in original IR objects; incremental parsing correctness relies on those flags staying coherent.
- Some CTF 1 concepts are adapted heuristically, such as inferring roles from old “meaning” and treating trace UUID as metadata stream UUID.
- Field-path translation traverses old compound field classes by indices and assumes the original IR structure remains consistent with those indices.

Study notes:
- This file is the compatibility bridge from the old TSDL parser to the newer shared metadata machinery.
- To understand CTF 1 support end-to-end, pair this with `metadata-stream-parser.cpp` rather than reading it in isolation.
