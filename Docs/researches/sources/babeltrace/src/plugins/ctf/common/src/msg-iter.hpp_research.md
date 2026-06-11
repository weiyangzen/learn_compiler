# Research: sources/babeltrace/src/plugins/ctf/common/src/msg-iter.hpp

Source group: `group-000032-f52681b60ed6`
Grouped report: `Docs/researches/groups/group-000032-f52681b60ed6_research.md`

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
