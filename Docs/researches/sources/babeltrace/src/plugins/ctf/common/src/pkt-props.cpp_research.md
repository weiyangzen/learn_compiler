# Research: sources/babeltrace/src/plugins/ctf/common/src/pkt-props.cpp

Source group: `group-000032-f52681b60ed6`
Grouped report: `Docs/researches/groups/group-000032-f52681b60ed6_research.md`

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
