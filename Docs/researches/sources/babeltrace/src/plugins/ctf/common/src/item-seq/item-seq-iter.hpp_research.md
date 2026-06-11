# Research: sources/babeltrace/src/plugins/ctf/common/src/item-seq/item-seq-iter.hpp

Source group: `group-000028-4f41f8e735e9`
Grouped report: `Docs/researches/groups/group-000028-4f41f8e735e9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/item-seq-iter.hpp`
- Purpose: defines `ctf::src::ItemSeqIter`, the core CTF decoding iterator that turns a `Medium` byte stream plus a `TraceCls` schema into a single-pass stream of reusable `Item` objects. It explicitly models packet, scope, event-record, scalar-field, string/blob, array, variant, and optional-field boundaries.
- Public surface:
  - Constructors accept `Medium::UP`, `TraceCls`, optional initial packet offset, and logger.
  - `seekPkt()` resets decoding to a packet offset without initial decode.
  - `next()` runs the state machine until an item or end-of-stream is produced.
  - `offset()` returns the current item’s sequence-relative bit offset.
- Important symbols/configuration:
  - Logging/error macros `CTF_SRC_ITEM_SEQ_ITER_CPPLOGE_APPEND_CAUSE_AND_THROW` and `CTF_SRC_ITEM_SEQ_ITER_CPPLOGT` prepend current bit offset to diagnostics.
  - `internal::BitOrder`, `internal::readFixedLenInt<>`, and `internal::varLenIntFieldVal<>` centralize bit-order, fixed-width integer, and LEB128/sign-extension logic.
  - `_State` is the dominant design axis: a very large `WISE_ENUM` encoding decode-specialized states by field kind, byte order, bit order, length, “save selector/length value”, and “has semantic role”.
  - `_StackFrame` tracks container traversal (`Struct`, arrays, optionals, variants, strings/blobs) with `restoringState`, `fc`, `elemIndex`, and `len`.
  - `_prepareToReadField()` maps `FcDeepType` directly to a specialized decode state, minimizing runtime branching after field-class analysis.
- Dependencies visible here:
  - CTF/model types from `item.hpp`, `medium.hpp`, and field/scope types such as `Fc`, `StructFc`, `ArrayFc`, `FixedLenBitArrayFc`, `VarLenUIntFc`, `TraceCls`, `Scope`, `UIntFieldRole`.
  - Buffer/bit utilities from `compat/bitfield.h` and `cpp-common/bt2c/*` (`align`, fixed-int readers, reversed-bit helpers, `DataLen`, logger, integer type helpers).
  - `NullCpFinder` for UTF-8/16/32 null-terminated string scanning.
  - `wise_enum` for state/scope logging.
- Integration role:
  - Sits between the low-level medium buffer API and higher-level consumers that process `Item` objects or `ItemVisitor`.
  - Encodes CTF-specific semantics directly: packet/content lengths, data stream/event record IDs, packet magic number, default clock timestamps, metadata stream UUID extraction, dependent-field selector/length saving, and padding exclusion.
  - Guarantees monotonic `Medium::buf()` offsets while allowing small overlapping buffer windows.
- Key implementation notes:
  - Item storage is static in `_mItems`; `_mCurItem` points into that pool, so iteration is single-pass and item references are ephemeral.
  - Offsets are carefully separated into buffer-in-packet, packet-in-sequence, and head-in-packet values; user-visible item offset is stored explicitly because some items are emitted after decoding has already advanced.
  - Alignment/padding is part of decode semantics: `_alignHead()` and `_skipPadding()` skip non-data padding rather than emitting it.
  - Non-byte-aligned fixed-length bit arrays must maintain compatible byte order across contiguous fields (`_checkLastFixedLenBitArrayFieldByteOrder()`).
  - Variable-length integers are decoded incrementally from LEB128 bytes; oversized encodings are rejected except for the narrow 10th-byte 64-bit case.
  - Float decoding reinterprets integer bits via a union, guarded by IEC-559 and size/alignment static assertions.
- Risks:
  - The `_State`/`_handleState()`/handler declaration matrix is huge and synchronization-sensitive; missing a case or mismatching `FcDeepType` mapping would cause aborts or wrong decode paths.
  - Stack lifecycle is subtle: some restored states depend on `this->_stackTop().fc` before `_stackPop()`, so pop timing is correctness-critical.
  - Many correctness rules are implicit in state naming and comments rather than type structure, which raises maintenance cost.
  - `default: bt_common_abort()` in several switches means incomplete future extensions fail hard.
- Study notes:
  - Read this as a decode DSL compiled into enum states: `FcDeepType -> _State -> _handle*State()`.
  - The most important cross-cutting concerns are alignment, content-length enforcement, saved selector/length propagation, and user-visible offset bookkeeping.
  - The Graphviz state-transition comment is part of the design documentation, not just incidental commentary.
