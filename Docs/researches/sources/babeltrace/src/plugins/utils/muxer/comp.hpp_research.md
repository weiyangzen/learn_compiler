# Research: sources/babeltrace/src/plugins/utils/muxer/comp.hpp

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/plugins/utils/muxer/comp.hpp`
- Purpose: declares muxer filter component class.
- Important symbols/config: final class `Comp` inheriting `bt2::UserFilterComponent<Comp, MsgIter>`, with `_getSupportedMipVersions`, `_inputPortConnected`, `_addAvailInputPort`.
- Dependencies: `msg-iter.hpp` and Babeltrace C++ component framework.
- Integration role: ties component lifecycle to `MsgIter` type at compile time.
- Risks: `MsgIter` is a friend, so iterator and component internals are intentionally coupled.
- Study notes: header is thin; most semantics are in constructor and message iterator implementation.
