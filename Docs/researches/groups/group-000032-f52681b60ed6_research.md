## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-generate-ir.cpp`

Purpose: converts the parsed TSDL AST (`ctf_node`) into mutable CTF IR objects (`ctf_trace_class`, stream/event/clock classes, and field classes), while enforcing many semantic and structural rules during construction.

Important symbols/configuration:
- Scope/alias machinery: `ctx_decl_scope`, `ctx_push_scope()`, `ctx_pop_scope()`, `ctx_decl_scope_lookup_*()`, `ctx_decl_scope_register_*()`.
- Attribute bitsets/macros: `_CLOCK_*_SET`, `_INTEGER_*_SET`, `_TRACE_*_SET`, `_STREAM_*_SET`, `_EVENT_*_SET`, plus `_IS_SET`/`_SET` for duplicate/missing-attribute checks.
- Field-class builders: `visit_integer_decl()`, `visit_floating_point_number_decl()`, `visit_string_decl()`, `visit_struct_decl()`, `visit_variant_decl()`, `visit_enum_decl()`, `visit_field_class_declarator()`.
- Top-level entity builders: `visit_env()`, `visit_clock_decl()`, `visit_trace_decl()`, `visit_stream_decl()`, `visit_event_decl()`.
- Finalization pipeline in `ctf_visitor_generate_ir_visit_node()`: update default clock classes, meanings, text array/sequence tagging, alignments, reference resolution, validation, and meaningless-header warnings.

Dependencies:
- AST model and helpers from `ast.hpp`.
- IR/container APIs from `ctf-meta.hpp` and related CTF IR functions (`ctf_field_class_*`, `ctf_trace_class_*`, `ctf_stream_class_*`, `ctf_event_class_*`).
- GLib containers/types (`GHashTable`, `GQuark`, `GString`, `GPtrArray`).
- Logging/cause propagation helpers from `logging.hpp` and `bt2c/logging.hpp`.
- Clock offset normalization from `normalize-clk-offset.hpp`.

Integration role:
- This is the main bridge between metadata parsing and the runtime decoding model used later by item decoding/message iteration.
- It is deliberately ordered: before any root declarations are resolved, `set_trace_byte_order()` extracts `trace.byte_order` so aliases using `native` can be interpreted correctly.
- It also inserts implicit objects when metadata is underspecified, for example implicit default clock classes, implicit stream class ID `0`, or implicit event ID `0` in constrained cases.

Risks:
- Heavy ownership transfer via raw pointers and manual `ctf_field_class_destroy()` makes error paths dense; correctness depends on strict “move then null” discipline.
- Several behaviors are intentionally permissive/heuristic: implicit stream/event IDs, automatic timestamp-to-clock mapping, and quirk handling for missing `stream_id`/clock mappings can hide metadata issues until later validation.
- Enum range mapping uses `ctf_field_class_enum_map_range(enum_decl, label, start.value.u, end.value.u)` even when inputs were parsed as signed; the signedness contract relies on downstream enum/int class behavior not shown here.
- `visit_floating_point_number_decl()` checks `_INTEGER_ALIGN_SET` instead of `_FLOAT_ALIGN_SET` for default alignment fallback, which is suspicious and worth verifying in the full tree.
- `node->visited` gates duplicate handling; repeated or incremental use requires callers to manage/reset AST visitation state correctly.

Study notes:
- Follow `visit_field_class_declarator()` closely: it explains how aliases, pointers, arrays, sequences, and nested declarators compose.
- The `map = clock.<name>.value` parsing path (`get_map_clock_name_value()`) and the automatic timestamp-field mapping logic are the key links from metadata text to clocked event time semantics.
- The root visitor’s pass order is important context for understanding why later decode code can assume resolved field classes and meanings.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-parent-links.cpp`

Purpose: walks the AST and assigns each child node’s `parent` pointer, establishing upward navigation required by later semantic validation.

Important symbols/configuration:
- `ctf_visitor_parent_links()` is the recursive dispatcher over all supported `NODE_*` kinds.
- `ctf_visitor_unary_expression()`, `ctf_visitor_type_specifier()`, and `ctf_visitor_field_class_declarator()` handle node-specific child wiring.
- Uses `node->visited` as an early-exit guard.

Dependencies:
- `ast.hpp` for node layouts and enums.
- `common/list.h` list traversal macros.
- Logging helpers for line-based error reporting.

Integration role:
- `ctf_visitor_semantic_check()` invokes this first, so semantic rules can inspect `node->parent`.
- Parent pointers are also useful for any later AST transformation/diagnostic code that needs context-sensitive checks.

Risks:
- In `ctf_visitor_field_class_declarator()`, the bitfield case sets `node->u.field_class_declarator.bitfield_len = node;` before recursing; that looks like an overwrite bug where `bitfield_len->parent = node` was probably intended.
- The function claims semantic validation “recreate[s]” parent links each time, but the `visited` short-circuit means that only works if visitation flags are cleared elsewhere.
- Coverage is explicit per node type; adding new AST node variants requires updating this visitor or parent links silently stop being complete.

Study notes:
- This file is small but foundational: semantic errors later depend on parent/child coherence checks established here.
- Compare its traversal cases with the semantic validator’s switch to understand the AST shape the rest of the metadata pipeline expects.

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-semantic-validator.cpp`

Purpose: performs AST-level semantic validation after parent links exist, rejecting structurally valid parses that are not allowed by TSDL/CTF semantics as implemented here.

Important symbols/configuration:
- Entry point: `ctf_visitor_semantic_check()`.
- Recursive engine: `_ctf_visitor_semantic_check()`.
- Focused rule helpers: `ctf_visitor_unary_expression()`, `ctf_visitor_field_class_specifier_list()`, `ctf_visitor_field_class_specifier()`, `ctf_visitor_field_class_declarator()`.
- Distinguishes structural incoherence (`-EINVAL`) from forbidden-but-recognized constructs (`-EPERM`).

Dependencies:
- Requires `ctf_visitor_parent_links()` from the sibling visitor.
- Uses AST node enums/layouts from `ast.hpp` and list traversal utilities.
- Logging attaches line numbers and parent/child node types to failures.

Integration role:
- Acts as a gate between raw parse tree and IR generation.
- Encodes policy constraints that IR generation assumes, such as:
  - left side of CTF expressions must be strings,
  - `.`/`->` links only within CTF expressions,
  - enumerator ranges must be one value or `start ... end`,
  - alias declarators are tightly restricted,
  - abstract arrays are forbidden for alias targets.

Risks:
- Like parent-links, it uses `node->visited` to skip already-visited nodes, so repeated validations depend on external visited-state handling.
- Validation is distributed across many parent-type switches; AST evolution requires synchronized updates or valid new constructs will be rejected as “incoherent”.
- The validator intentionally encodes implementation limits, not just grammar rules; for example alias restrictions and nested-unary-expression bans may be stricter than a broader grammar permits.

Study notes:
- This file explains many “why” constraints later mirrored by `visitor-generate-ir.cpp` error paths.
- The alias-related rules in `ctf_visitor_field_class_declarator()` are especially important for understanding why IR generation can treat alias identifiers as normalized strings.

## `sources/babeltrace/src/plugins/ctf/common/src/msg-iter.cpp`

Purpose: converts decoded CTF item sequences into libbabeltrace2 messages, maintaining packet/event state, field population state, clock snapshots, and a few trace-quirk workarounds.

Important symbols/configuration:
- Core public method: `MsgIter::next()`.
- Item dispatcher: `MsgIter::_handleItem(const Item&)` with per-item overloads.
- Message lifecycle helpers: `_createEventMsg()`, `_emitPktBeginMsg()`, `_emitDelayedPktBeginMsg()`, `_createPktEndMsgAndUpdateCurDefClkVal()`, `_addMsgToQueue()`, `_releaseNextMsg()`.
- Quirk handling is driven by `MsgIterQuirks`: `pktEndDefClkValZero`, `eventRecordDefClkValGtNextPktBeginDefClkVal`, `eventRecordDefClkValLtPktBeginDefClkVal`.
- String/BLOB support: `_handleStrFieldBeginItem()`, `_handleStrFieldEndItem()`, `_handleStrRawDataItem()`, `_handleBlobRawDataItem()`.

Dependencies:
- libbabeltrace2 C++ wrappers for messages, streams, packets, fields.
- `ItemSeqIter` and item classes from `item-seq`.
- `TraceCls`/metadata IR to interpret items.
- `NullCpFinder` and `UnicodeConv` for UTF-16/UTF-32 string handling.
- `fmt` for pointer/value logging.

Integration role:
- This is the runtime decoder-facing layer after metadata IR is built.
- It expects `ItemSeqIter` to decode raw medium data into typed items and then materializes the final BT message stream consumed by the rest of Babeltrace.
- It also enforces stream consistency across contiguous packets (`DataStreamInfoItem`) and validates metadata stream UUIDs when present.

Risks:
- The message queue is a fixed array of size 3; correctness relies on the guarantee that one input item emits at most three messages.
- Several TODOs remain for decreasing/non-monotonic counters (`discarded event record counter`, packet `seqNum`), so malformed or wraparound traces may not be handled robustly.
- `_handleStrFieldEndItem()` lacks a `break` after the UTF-16/UTF-32 conversion case; current control flow happens to fall through to `default: break`, but it is brittle style.
- State is tightly coupled: `_mCurMsg`, `_mCurPkt`, `_mCurScopeField`, `_mStack`, and multiple clock-snapshot optionals must stay synchronized across item ordering assumptions.
- Skipping whole scopes with `_mSkipItemsUntilScopeEndItem` is efficient, but it assumes the item stream’s scope nesting is well-formed.

Study notes:
- Read `next()` together with `_handleItem(const Item&)` to understand the control model: items are sequential, but message emission can lag or fan out.
- `PktInfoItem` and `EventRecordInfoItem` are the most semantically important handlers because they create packet/event messages and inject discarded-events/packets messages.
- The field-population path is stack-driven; this becomes much clearer when paired with `_StackFrame` in the header.

## `sources/babeltrace/src/plugins/ctf/common/src/msg-iter.hpp`

Purpose: declares the CTF message iterator, its quirk knobs, and the internal stack/frame machinery used to populate nested BT fields while consuming item sequences.

Important symbols/configuration:
- `struct MsgIterQuirks`: explicit feature flags for known trace timestamp bugs.
- `class MsgIter`: constructor, `next()`, and a large set of private item handlers.
- `_StackFrame`: abstracts current position within a structure, variant, option, or array field.
- `_OptUll`: local alias for optional clock/counter/snapshot values.
- Internal state includes `_mMsgQueue`, `_mStack`, `_mCurMsg`, `_mCurPkt`, scope state, per-packet snapshots, string decoding state, and logging visitor.

Dependencies:
- BT C++ wrappers (`message`, `self-message-iterator`, `trace-ir`).
- `item-seq` interfaces and visitors.
- `metadata/ctf-ir.hpp` for trace/data-stream class types.
- `null-cp-finder.hpp` and `unicode-conv.hpp`.

Integration role:
- Defines the ABI/contract between medium decoding (`ItemSeqIter`) and BT message production.
- Encapsulates quirks so callers choose compatibility behavior at construction time instead of scattering workarounds through the decode path.

Risks:
- `_StackFrame` stores active field wrappers in a tagged union and assumes they are trivially destructible; the static asserts protect that assumption, but any wrapper API change would make this header fragile.
- `curSubField()` relies on exact subfield traversal order matching the item stream’s order; a mismatch between metadata-driven decoding and emitted item ordering would corrupt population.
- `_mCurScopeField` is restricted to `bt2::StructureField`, so scope roots are assumed to be structures.

Study notes:
- `_StackFrame` is the key abstraction: variants/options always expose a single selected child while structs/arrays advance an index.
- The fixed-size `_mMsgQueue` explains why `msg-iter.cpp` can cheaply return one message at a time without heap-backed queueing.

## `sources/babeltrace/src/plugins/ctf/common/src/null-cp-finder.hpp`

Purpose: provides a small stateful utility to find the first encoded U+0000 codepoint across buffer boundaries when decoding UTF-8/16/32 string data incrementally.

Important symbols/configuration:
- Templated class `NullCpFinder<CodeUnitLenV>`.
- `findNullCp(const bt2c::ConstBytes buffer)` returns an iterator just past the encoded null codepoint, or `std::nullopt`.
- Internal carry state: `_mCodeUnitBuf` and `_mCodeUnitBufLen`.

Dependencies:
- `bt2c::ConstBytes` alias type.
- Standard library `std::array` and `std::optional`.

Integration role:
- Used by `MsgIter` when handling raw string data for UTF-16 and UTF-32 encodings where a null codepoint may straddle medium buffers.
- Avoids forcing the medium/item layer to align buffers on code-unit boundaries.

Risks:
- The implementation only detects all-zero code units; correctness depends on upstream already knowing endianness and code-unit width.
- State persists across calls, so callers must reinitialize or replace the finder when starting a new string; `MsgIter` does this explicitly.
- `_mCodeUnitBuf` is not zero-initialized in the class definition, but correctness depends only on bytes up to `_mCodeUnitBufLen`.

Study notes:
- The large comment is effectively the design spec; it explains why this helper exists better than the code alone.
- This class is intentionally minimal and reusable for any incremental fixed-width Unicode decoding path.

## `sources/babeltrace/src/plugins/ctf/common/src/pkt-props.cpp`

Purpose: reads just enough of a packet through `ItemSeqIter` to extract packet-level properties such as expected lengths, stream identity, and selected snapshots.

Important symbols/configuration:
- Local `ReadPacketPropertiesItemVisitor` captures:
  - `DataStreamInfoItem`: data stream class and optional stream ID.
  - `PktInfoItem`: expected total/content lengths and default clock/discarded-event snapshots, then marks completion.
- Public function `readPktProps(...)` drives an `ItemSeqIter` until `PktInfoItem` is seen.

Dependencies:
- `ItemSeqIter`, `ItemVisitor`, and `LoggingItemVisitor`.
- `TraceCls` metadata IR and `Medium`.
- `PktProps` from the header.

Integration role:
- Lightweight packet introspection path for callers that need packet metadata without constructing full BT messages.
- Reuses the same item-sequence decoding layer as `MsgIter`, which keeps packet-property parsing consistent with full decode behavior.

Risks:
- Assumes `ItemSeqIter` will eventually yield both `DataStreamInfoItem` and `PktInfoItem`; the loop asserts `item` is non-null and does not handle premature exhaustion.
- Logging condition checks `parentLogger.wouldLogT()` instead of the locally derived `logger`, so trace-level logging depends on the caller logger object rather than the scoped child logger.

Study notes:
- This file is intentionally narrow: it shows which packet properties are considered first-class for fast-path access.
- It is a good entry point for understanding `ItemSeqIter` output before dealing with the more complex `MsgIter`.

## `sources/babeltrace/src/plugins/ctf/common/src/pkt-props.hpp`

Purpose: declares the packet-properties data structure and the helper API to extract it from a packet at a given medium offset.

Important symbols/configuration:
- `struct PktProps`:
  - `expectedTotalLen`, `expectedContentLen`
  - `dataStreamCls`, `dataStreamId`
  - nested `snapshots` containing discarded-event counter and begin/end default clock values
- `readPktProps(const TraceCls&, Medium::UP, bt2c::DataLen, const bt2c::Logger&)`

Dependencies:
- `bt2c::DataLen`
- logging type
- `Medium`
- metadata IR (`TraceCls`, `DataStreamCls`)

Integration role:
- Defines the compact result type shared by packet-probing callers.
- Keeps packet inspection independent from the heavier message-iterator state machine.

Risks:
- `dataStreamCls` is a raw pointer with no ownership semantics documented here; callers must treat it as borrowed from the supplied trace class.
- The struct exposes many optionals, so callers need to handle absent lengths/IDs/snapshots explicitly.

Study notes:
- This header is simple, but it reveals the packet metadata surface area the plugin cares about before full decoding.
