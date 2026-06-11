## `sources/babeltrace/src/plugins/ctf/common/metadata/ctf-ir.hpp`
- Purpose: defines the common CTF metadata intermediate representation for the `ctf` plugin, spanning field classes, clock/data-stream/event-record/trace classes, selector locations, and adapters to optional libbabeltrace2 objects.
- Core architecture: `Fc<UserMixinsT>` is the polymorphic base for all field classes, carrying `FcType`, alignment, optional attributes, visitor dispatch, clone support, and a borrowed `bt2::FieldClass`. The hierarchy is explicitly documented and split into fixed-length scalars, varlen integers, strings, blobs, arrays, structs, optionals, and variants.
- Extensibility mechanism: `UserMixinsT` lets callers inject per-class state/behavior by inheritance. Constructors thread mixin values through the hierarchy, and `DefUserMixins` provides empty defaults. This is a deliberate compile-time customization point, but it requires all mixins used by `clone()` to remain copy-constructible.
- Type system details: `FcType` values are bitwise-composed trait masks via `internal::FcTypeTraits`; all `isXxx()` queries on `Fc` exploit those bits instead of RTTI. `asXxx()` helpers then `static_cast` after `BT_ASSERT_DBG` checks.
- Important symbols/configuration: `ByteOrder`, `BitOrder`, `DispBase`, `StrEncoding`, `Scope`, `UIntFieldRole`, `ClkOffset`, `ClkOrigin`, `OptAttrs`, and `defaultBlobMediaType` encode metadata semantics directly in the IR. `FieldLoc` supports absolute and relative paths, including `std::nullopt` path segments for “go to parent structure field”.
- Compound/container behavior: arrays, structs, optionals, and variants own nested `Fc` objects via `unique_ptr`; variants/options and struct members clone nested field classes in copy constructors. `StructFc` and `VariantFc` provide name lookup by linear scan and keep effective alignment as the max of child alignments and minimum alignment.
- Integration role: this header is the schema backbone for metadata parsing and decoding. `fcContainsUIntFcWithRole()` recursively traverses field trees using `ConstFcVisitor`, and `DataStreamCls` caches whether packet context contains a `DefClkTs` role, which feeds runtime decoding decisions.
- Dependency surface: depends on bt2 wrappers (`clock-class.hpp`, `field-class.hpp`, `trace-ir.hpp`), `bt2c::DataLen`, wise-enum macros, assertions, and range-set utilities from `int-range-set.hpp`. It is header-only and template-heavy, so ABI and compile-time cost are significant.
- Risks/study notes: many invariants are assertion-only (`BT_ASSERT`/`BT_ASSERT_DBG`), so malformed construction may only fail in debug or at specific call sites. Some setters replace owned child field classes without recomputing parent effective alignment or cached role flags, so correctness may rely on objects being treated as mostly immutable after construction. Name/ID lookup maps in `DataStreamCls`/`TraceCls` are populated only through `add...Cls()` helpers.

## `sources/babeltrace/src/plugins/ctf/common/metadata/int-range-set.hpp`
- Purpose: small utility wrapper representing a set of integer ranges, used by metadata IR for enum mappings and selector ranges.
- Important symbols: `IntRangeSet<ValT>`, aliases `UIntRangeSet` and `SIntRangeSet`, and nested aliases `Val`, `Range`, `Set`.
- Behavior: stores `std::set<IntRange<ValT>>`, exposes iteration and equality, and provides `contains()` and `intersects()` by scanning all stored ranges.
- Dependencies: relies only on `<set>`, `<utility>`, and `int-range.hpp`.
- Integration role: this is the range container behind field mappings (`WithMappingsMixin`), optional selector enablement, and variant option selection in `ctf-ir.hpp`.
- Risks/study notes: there is no normalization or merge logic, so overlapping or redundant ranges are preserved as-is. `contains()` and especially `intersects()` are O(n) and O(n*m), which is acceptable for metadata-sized sets but not optimized.

## `sources/babeltrace/src/plugins/ctf/common/metadata/int-range.hpp`
- Purpose: defines an inclusive integer interval abstraction used throughout metadata mapping/selector logic.
- Important symbols: `IntRange<ValT>`, aliases `UIntRange` and `SIntRange`, `makeTemp()`, `contains()`, `intersects()`, and ordering/equality operators.
- Behavior: stores inclusive lower/upper bounds; normal construction asserts `lower <= upper`, while `makeTemp()` skips validation for temporary or intermediate use.
- Dependencies: only `common/assert.h`.
- Integration role: serves as the element type inside `IntRangeSet`, which in turn backs integer mappings and selector range checks in the IR.
- Risks/study notes: range validity is enforced only by debug assertion in the validated constructor. Ordering is lexicographic by `(lower, upper)`, which is suitable for `std::set` storage but does not imply disjointness or interval-tree semantics.

## `sources/babeltrace/src/plugins/ctf/common/metadata/json-strings.hpp`
- Purpose: centralizes JSON key/value literals for CTF metadata serialization/parsing.
- Important symbols: a large set of `inline constexpr auto` string constants under `ctf::jsonstr`, covering field-class kinds, structural keys, clock/data-stream/event-record concepts, encodings, byte/bit orders, roles, and log levels.
- Dependencies: none beyond the header guard and namespace.
- Integration role: avoids duplicated string literals across metadata JSON readers/writers and reduces typo risk when mapping IR concepts to JSON.
- Risks/study notes: this file is purely declarative, but it implicitly defines a wire-format vocabulary. Renaming constants or changing values would be schema-breaking. The namespace includes both keys (`type`, `attributes`) and enum-like values (`utf-8`, `big-endian`), so callers must use the right class of token.

## `sources/babeltrace/src/plugins/ctf/common/src/clk-cls-cfg.hpp`
- Purpose: holds source-side clock-class override/configuration knobs.
- Important symbols: `ctf::src::ClkClsCfg` with `offsetSec`, `offsetNanoSec`, and `forceOriginIsUnixEpoch`.
- Dependencies: only `<cstdint>`.
- Integration role: likely passed into source-side metadata or clock setup code to adjust origin/offset without mutating the IR type definitions themselves.
- Risks/study notes: semantics are intentionally narrow and transport-level; there is no validation here for nanosecond range or consistency between offset fields.

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/item-seq-iter.cpp`
- Purpose: implements a large part of the CTF source item-sequence decoder state machine, turning packet/event-record bytes from a `Medium` into user-visible items while traversing metadata-driven field classes.
- Core flow in visible code: constructors bind a `TraceCls`, logger, and saved-key-value storage, with optional initial packet seek. `seekPkt()` resets buffer/state to start decoding from a packet offset. Packet lifecycle handlers progress through `TryBeginReadPkt -> BeginReadPktContent -> scopes -> event records -> EndReadPkt`.
- Important state handling: `_resetForNewPkt()` clears per-packet decoding state, informative items, expected lengths, default clock value, and varlen integer accumulators. `_updateDefClkVal()` reconstructs the running default clock timestamp, handling partial-width updates and single-wrap assumptions.
- Scope and compound-field integration: `_handleCommonBeginReadScopeState()` / `_handleCommonEndReadScopeState()` emit scope begin/end items and descend into struct fields. Array/string/blob/optional/variant handlers use `ctf-ir.hpp` field classes (`asStruct()`, `asDynLenArray()`, `selFieldLoc()`, etc.) to drive alignment, length lookup, and nested traversal.
- Metadata-dependent decoding: packet/data-stream/event-record class resolution uses IDs extracted from fields and lookups on trace/data-stream classes. If IDs are absent, the decoder falls back to “exactly one class exists” assumptions. Packet length fields and default-clock roles influence runtime behavior.
- Raw-content handling: string/blob readers require packet content bytes, check against remaining packet content length, emit raw-data items, and track byte counts on a stack frame. Metadata-stream UUID has dedicated fast paths for static arrays and blobs, assembling bytes into `_mCurMetadataStreamUuid`.
- Scalar decoding dispatch: the bulk of the file is a dense matrix of tiny handlers selecting template instantiations for fixed-length bit arrays/bitmaps/bools/floats/ints, with dimensions for byte order, natural vs reversed bit order, fixed access width, role handling, and whether to save decoded values for later dependent fields.
- Dependencies visible here: `item-seq-iter.hpp`, `item.hpp`, assertions, `bt2c::DataLen` literals, logger/error macros, and many helper methods/types defined elsewhere in the class (`_state`, `_prepareToTryReadScope`, `_requireContentData`, `_handleCommonReadFixedLenUIntFieldState`, `_savedUIntKeyVal`, `_updateForUser`).
- Integration role: this is the runtime consumer of the metadata IR. It binds field semantics like alignment, selectors, dynamic lengths, and clock roles to actual byte-level decoding and item emission.
- Risks/study notes: the file is highly stateful and correctness depends on many invariants that are asserted rather than structurally enforced. There is substantial template/state explosion, so maintenance risk is mostly around adding a new field mode and updating all dispatch combinations. Several comments document reentrancy and partial-buffer behavior; those are worth studying first because medium reads can suspend/resume decoding mid-field.
