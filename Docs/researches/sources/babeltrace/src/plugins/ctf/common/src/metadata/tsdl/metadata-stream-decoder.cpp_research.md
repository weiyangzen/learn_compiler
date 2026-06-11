# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/metadata-stream-decoder.cpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/metadata-stream-decoder.cpp`
Implements `MetadataStreamDecoder`, which distinguishes packetized versus plain-text metadata sections, validates packet headers, enforces consistent packet UUID/version, and concatenates packet payloads into plain text. Key internals are `_PktHeader`, `_getByteOrder()`, `PktHeaderReader`, `_readPktHeader()`, `_validatePktHeader()`, `_textFromPacketizedMetadata()`, and `_maybeSetMetadataStreamType()`, with explicit rejection of compression, encryption, checksum verification, and non-1.8 packet versions. Integration-wise this is the first stage before scanning/parsing; main risks are strict format expectations, partial trailing buffers being only warned-and-stopped, and permanent mode locking after the first `decode()` call.
