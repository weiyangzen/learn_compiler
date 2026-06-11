# Research: sources/babeltrace/src/plugins/ctf/common/src/msg-iter.cpp

Source group: `group-000032-f52681b60ed6`
Grouped report: `Docs/researches/groups/group-000032-f52681b60ed6_research.md`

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
