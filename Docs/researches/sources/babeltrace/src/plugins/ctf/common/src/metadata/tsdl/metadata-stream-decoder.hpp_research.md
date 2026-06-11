# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/metadata-stream-decoder.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/metadata-stream-decoder.hpp`
Declares `MetadataStreamPacketInfo` and `MetadataStreamDecoder`, documenting the two operating modes and the invariant that the first buffer fixes stream type permanently. Important configuration/state symbols are `_mPktInfo`, `_mPktIdx`, `_mStreamType`, and `_PktHeader::len`; it also exposes `pktInfo()` so later stages can inspect packet metadata such as UUID and byte order. Study note: the API contract requires `buffer.size() >= 4`, making header detection an explicit precondition.
