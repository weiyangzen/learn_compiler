## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/item.hpp`
- Purpose: Defines the item-sequence object model emitted by `ItemSeqIter`: packet/scope/event delimiters, metadata items, numeric field values, raw byte spans, and composite-field begin/end markers.
- Important symbols: `Item::Type` is a large `WISE_ENUM` covering all runtime item kinds; `Item::accept(ItemVisitor&)` is the main dynamic-dispatch hook; `isX()`/`asX()` provide fast type tests and unchecked casts; `FieldItem`, `NumberFieldItem`, `ArrayFieldBeginItem`, `BlobFieldBeginItem`, `VariantFieldBeginItem`, and `OptionalFieldBeginItem` form the reusable hierarchy for decoded field instances.
- Dependencies: Tied directly to source-side CTF IR types from `metadata/ctf-ir.hpp` (`Fc`, `DataStreamCls`, `EventRecordCls`, `Scope`, role-bearing field classes), `bt2c::DataLen`, `bt2c::Uuid`, and `ItemVisitor`. Most concrete items are `friend class ItemSeqIter`, so construction/mutation is intentionally centralized in the iterator/decoder.
- Integration role: This is the ABI for downstream consumers of decoded CTF content. Packet header/context, event record metadata, composite boundaries, and raw payload bytes are all normalized into a single visitor-friendly stream.
- Risks: `asX()` methods are plain `static_cast`s with no runtime check, so callers must guard with `type()`/`isX()` or use the visitor path. `FieldItem::cls()` dereferences `_mCls` unconditionally. `RawDataItem` is a zero-copy view over medium-owned data, so lifetime depends on the backing `Buf`.
- Study notes: The templated `cls()` methods in `VariantFieldWithIntSelBeginItem`, `VariantFieldWithIntSelEndItem`, `OptionalFieldWithIntSelBeginItem`, and `OptionalFieldWithIntSelEndItem` visibly recurse on `this->cls()` instead of delegating to a base implementation; as written, those accessors look buggy. Comments also still mention `StrFieldSubstrItem`, while visible string/BLOB payload transport is `RawDataItem`.

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/logging-item-visitor.cpp`
- Purpose: Implements a trace-level diagnostic visitor that formats item-specific details into structured log messages.
- Important symbols: `LoggingItemVisitor::visit(...)` overloads for selected item types; helper functions such as `appendField()`, `appendDataLenBitsField()`, `tryAppendClsIdentity()`, `appendFixedLenBitArrayFieldItemFields()`, and `appendIntFieldItemVal()` centralize formatting policy; `_log()` emits `"type=..."` plus per-item extras.
- Dependencies: Uses `fmt`, `wise_enum::to_string`, `bt2c::Logger`, `BT_CPPLOGT`, `bt_common_abort`, and field metadata from `item.hpp`/`ctf-ir.hpp`.
- Integration role: Intended for decoder/iterator tracing when `_mLogger.wouldLogT()` is true, giving visibility into parsed packet structure, field lengths, roles, selectors, and class identity.
- Risks: `visit(const RawDataItem&)` labels the dump `first-bytes`, but it logs the entire buffer slice, which can produce noisy logs for large payloads. Integer formatting aborts on an unexpected `DispBase`, so enum drift becomes fatal here instead of degraded logging.
- Study notes: Only some item types have specialized formatting; everything else falls back to `visit(const Item&)`, which logs just the item type. Class identity logging is limited to classes exposing `id/ns/name/uid`.

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/logging-item-visitor.hpp`
- Purpose: Declares `LoggingItemVisitor`, the concrete `ItemVisitor` used to log decoded items.
- Important symbols: Two constructors (`"Processing item"` default or custom intro), targeted `visit(...)` overrides for metadata-bearing and field-bearing items, and private `_log()`/`_mIntro`/`_mLogger`.
- Dependencies: Depends on `item-visitor.hpp`, `item.hpp`, and `cpp-common/bt2c/logging.hpp`.
- Integration role: Gives callers a ready-made visitor to inspect the item stream without embedding per-item logging logic in decoders or iterators.
- Risks: The header declares `_log(const Item&, const std::ostringstream&)` but does not include `<sstream>`, so it relies on includer order for completeness.
- Study notes: The override list is intentionally selective; the base visitor must provide default routing for the many item types not declared here.

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/medium.cpp`
- Purpose: Implements the small `Buf` utility used by mediums and raw-data items.
- Important symbols: `Buf::Buf(addr, size)` asserts byte-granular size; `Buf::slice(offset)` returns a tail view with pointer arithmetic and reduced `DataLen`.
- Dependencies: Only depends on `medium.hpp`, `common/assert.h`, and `bt2c::DataLen`.
- Integration role: Supports zero-copy reads by letting decoders request subviews into a medium-provided memory region.
- Risks: Visible checks only enforce `!hasExtraBits()` and bounds; header comments promise stronger preconditions (`addr != nullptr`, non-zero size) than the implementation enforces.
- Study notes: `slice()` is byte-oriented only; bit-granular slicing is explicitly rejected by the debug assertions.

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/medium.hpp`
- Purpose: Declares the byte-buffer abstraction (`Buf`), the `NoData` exception, and the abstract `Medium` interface for supplying trace bytes.
- Important symbols: `Buf::addr()`, `Buf::size()`, `Buf::slice()`, `Medium::buf(offset, minSize)`, and `Medium::UP`.
- Dependencies: Uses `<memory>`, `<cstdint>`, and `bt2c::DataLen`.
- Integration role: This is the data-source seam for item-sequence decoding; mediums own the memory, while decoders borrow short-lived `Buf` views and turn them into `RawDataItem`s or decoded values.
- Risks: Documentation is partly stale: it mentions `nextBuf()` and `seek()`, but the actual interface only exposes `buf()`. The contract also says each call invalidates the previous buffer, so consumers must not retain `Buf`-derived pointers across reads.
- Study notes: `Medium::buf()` is offset-based rather than cursor-based; the decoder is responsible for offset tracking.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/ctf-ir.cpp`
- Purpose: Implements source-specific CTF IR factories and mixin glue on top of the common `ctf::ir` API.
- Important symbols: `createFieldLoc()`, the `createFixedLen*` / `createVarLen*` / `create*StrFc` / `create*BlobFc` / `create*ArrayFc` / `createStructFc` / `createOptionalFc` / `createVariantFc` / `create*Cls` factory family, plus mixin methods like `ClkClsMixin::sharedLibCls()` and `TraceClsMixin::sharedLibCls()`.
- Dependencies: Depends on `ctf-ir.hpp`, common IR templates, `bt2` shared-class wrappers, and `bt_common_abort`.
- Integration role: Converts parsed metadata properties into specialized IR nodes whose `FcDeepType` encodes decoder-relevant details such as byte order, bit-order reversal, standard widths, roles, and metadata-stream UUID semantics.
- Risks: The deep-type selection logic is duplicated across many nested switch trees; adding a new encoding/role/width variant requires updates in multiple places. “Impossible” states call `bt_common_abort()`, so missed validation upstream can become process aborts.
- Study notes: `isStdBitArrayFc()` is the key classifier for optimized fixed-width paths. Static BLOB/array metadata-stream UUID behavior is represented in deep type, not via extra runtime state in the factory bodies.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/ctf-ir.hpp`
- Purpose: Declares the source-component-specific CTF IR surface, especially the `FcDeepType` enum and mixins that augment common IR nodes with decoder/runtime metadata.
- Important symbols: `FcDeepType` (large enum encoding optimized decode cases), `KeyValSavingIndexes`, `FcSet`, mixins `FieldLocMixin`, `FcMixin`, `KeyFcMixin`, `DependentFcMixin`, `TraceClsMixin`, `ClkClsMixin`, the `CtfIrMixins` bundle, and the alias layer (`using FixedLenUIntFc = ...`, etc.).
- Dependencies: Builds on `cpp-common/bt2/trace-ir.hpp`, `bt2c::observable`, `bt2c::text-loc`, `wise-enum`, and the shared common IR header `../../metadata/ctf-ir.hpp`.
- Integration role: This header is the bridge between parsed metadata and the decoder state machine. `FcDeepType` lets decoders dispatch on a single value instead of recomputing byte order, width, or save-value requirements dynamically.
- Risks: `KeyFcMixin::addKeyValSavingIndex()` mutates `_mDeepType` through a massive switch; if a new deep type is added and not mapped here, saved-key behavior silently stops upgrading. `DependentFcMixin` explicitly warns that `savedKeyValIndex()`/`keyFcs()` mutations are unsafe if clones may still happen.
- Study notes: `TraceClsMixin` tracks `savedKeyValCount()` and exposes an observable so runtime components can resize/save-key storage when metadata analysis changes requirements.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-fc-builder.cpp`
- Purpose: Builds source-side field classes from CTF 2 JSON field-class values and alias references.
- Important symbols: Helpers for role extraction (`uIntFieldRolesOfJsonUIntFc()`), integer range decoding (`intRangeSetFromJsonIntRangeSet()`), integer mappings, `fieldLocOfJsonFc()`, and the `fcFromJson*` family; `Ctf2FcBuilder::buildFcFromJsonVal()`, `addFcAlias()`, `_aliasedFc()`, and composite builders for arrays/structs/optionals/variants.
- Dependencies: Uses JSON helpers (`JsonVal`, `JsonObjVal`, `raw*Val`, location tracking), `json-strings.hpp`, `ctf-ir.hpp` factories, logging/error macros, and `contains`.
- Integration role: This is the metadata parser’s field-class construction engine. It handles scalar creation, recursive composite expansion, alias cloning, and early conversion of JSON selectors/length references into `FieldLoc` and range objects.
- Risks: Static-length BLOB metadata-stream UUID detection is `jsonRoles && jsonRoles->asArray().size() > 0`, which treats any non-empty `roles` array as the UUID role. Optional/variant builders intentionally create unsigned-selector forms first and defer signedness resolution, so type mismatches are not rejected at build time.
- Study notes: Alias references return `clone()`, not shared instances. `null` elements in a JSON field-location path are preserved as `std::nullopt`, which matters for later path normalization.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-fc-builder.hpp`
- Purpose: Declares the `Ctf2FcBuilder` façade and its alias map.
- Important symbols: `buildFcFromJsonVal()`, `addFcAlias()`, `_aliasedFc()`, `_fcFromJsonArrayFc()`, `_fcFromJsonStructFc()`, `_fcFromJsonOptionalFc()`, `_fcFromJsonVariantFc()`, `_mFcAliases`, and `_mLogger`.
- Dependencies: Depends on JSON value/location utilities, logging, and `../ctf-ir.hpp`.
- Integration role: Provides a stateful helper that the metadata-stream parser reuses across fragments so field-class aliases declared earlier remain available later.
- Risks: Alias storage is by `unique_ptr`, so builder state is non-copyable by design; callers must keep one long-lived builder for a stream if they need alias continuity.
- Study notes: The interface surface is intentionally small; all JSON-shape branching is hidden in the `.cpp`.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-metadata-stream-parser.cpp`
- Purpose: Parses a CTF 2 metadata stream encoded as a JSON text sequence into a `TraceCls` plus clock/data-stream/event-record classes, with scope/role validation.
- Important symbols: `parse()`, `_parseFragments()` using ASCII RS (`0x1e`) framing, `_handleFragment()` dispatch, `_handleFcAliasFragment()`, `_handleTraceClsFragment()`, `_handleClkClsFragment()`, `_handleDataStreamClsFragment()`, `_handleEventRecordClsFragment()`, `_scopeFcOfJsonVal()`, and validators for packet-header roles and clock-timestamp-role legality.
- Dependencies: Uses the base `MetadataStreamParser`, JSON parser/validator machinery, `Ctf2FcBuilder`, `fcsWithRole`, `normalizeFieldLocs`, `resolveFcsWithIntSel`, `validateScopeFcRoles`, and many logging/error helpers.
- Integration role: This is the high-level CTF 2 ingestion pipeline. It assembles fragmented metadata, resolves cross-fragment references (clock class IDs, data-stream class IDs, aliases), normalizes field locations, resolves integer-selector field classes, and enforces role placement rules before decoders ever see the IR.
- Risks: The parser assumes complete fragments per `parseSection()` call; fragment splitting is not incremental JSON parsing. Many semantic checks depend on prior normalization/resolution passes, so bad metadata may travel some distance before failing. Custom clock origins rely on assertions that `name` and `uid` exist.
- Study notes: The parser auto-creates a default trace class when a data-stream/event fragment appears before an explicit trace-class fragment. Packet magic validation is strict: first member of packet-header struct, fixed-length unsigned integer, 32 bits, and unique.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-metadata-stream-parser.hpp`
- Purpose: Declares the stateful CTF 2 metadata-stream parser and its private parsing/validation helpers.
- Important symbols: constructor, static `parse()`, `_parseSection()`, `_parseFragments()`, `_parseFragment()`, `_handle*Fragment()` family, scope-conversion helpers, `_loc()` for stream-relative `TextLoc`, and state such as `_mCurOffsetInStream`, `_mCurFragmentIndex`, `_mClkClasses`, and `_mFcBuilder`.
- Dependencies: Depends on Babeltrace component types, `ctf-ir.hpp`, the metadata-parser base class, the field-class builder, and JSON fragment validators.
- Integration role: Defines the parser’s long-lived state model: current stream offset for error reporting, accumulated clock-class table, persisted field-class aliases, and the evolving trace class.
- Risks: The header declares `_validateTraceClsFragmentRoles()` and `_traceClsScopeFcOfJsonVal()`, but no visible definitions/use sites appear in the provided `.cpp`, which suggests stale declarations or omitted implementation elsewhere. A few comments are inconsistent with the implementation, notably the `_scopeFcOfJsonVal()` key-presence description.
- Study notes: `_loc()` computes byte offsets relative to the whole metadata stream, not just the current fragment, which explains the parser’s careful offset bookkeeping.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/fcs-with-role.cpp`
- Purpose: Implements a recursive IR visitor that finds field classes carrying specific unsigned-integer roles and/or the static-BLOB metadata-stream UUID role.
- Important symbols: Internal `Finder` visitor, `_tryAddUIntFc()`, recursive traversal over arrays/structs/optionals/variants, and exported `fcsWithRole()`.
- Dependencies: Depends on `ConstFcVisitor`, field-class aliases from `ctf-ir.hpp`, and `bt2c::contains`.
- Integration role: Used by metadata validation to locate role-bearing fields anywhere inside a scope tree, for checks like packet magic uniqueness and metadata-stream UUID legality.
- Risks: Results are returned as `std::unordered_set<const Fc *>`, so diagnostic selection order is nondeterministic. Traversal only recognizes roles on unsigned integer FCs and static-length BLOB FCs, matching current schema assumptions.
- Study notes: Composite nodes are not themselves collected; the finder only collects leaf FCs with relevant role semantics while still descending through containers.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/fcs-with-role.hpp`
- Purpose: Declares the role-finder utility for field-class trees.
- Important symbols: `fcsWithRole(const Fc&, const UIntFieldRoles&, bool)`.
- Dependencies: Only depends on `../ctf-ir.hpp` and `<unordered_set>`.
- Integration role: Small helper API used by parser-side validators to keep role-scanning logic out of validation code.
- Risks: The return type exposes raw `const Fc*` identity; callers must ensure the underlying IR tree outlives the result set.
- Study notes: The boolean flag is specifically for the metadata-stream UUID role on static-length BLOBs; it is not a generic “include all non-integer roles” switch.
