# Research: sources/babeltrace/src/plugins/ctf/common/src/pkt-props.hpp

Source group: `group-000032-f52681b60ed6`
Grouped report: `Docs/researches/groups/group-000032-f52681b60ed6_research.md`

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
