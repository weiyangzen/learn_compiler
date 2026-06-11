# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser-utils.cpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser-utils.cpp`
Purpose: version dispatch and parser factory helpers for metadata streams.

Important symbols/configuration:
- `getMetadataStreamMajorVersion()` treats leading byte `30` (record separator) as CTF 2, otherwise CTF 1.
- `createMetadataStreamParser(...)` overloads choose `Ctf1MetadataStreamParser` or `Ctf2MetadataStreamParser`.
- `parseMetadataStream(...)` uses static one-shot parse helpers on the concrete parsers.

Dependencies/integration:
- Depends on both CTF 1 TSDL and CTF 2 JSON parser implementations.
- Centralizes version selection for callers that only have raw metadata bytes.

Risks:
- Version sniffing is intentionally minimal; malformed or empty buffers are only guarded by `BT_ASSERT(buffer.data())` in the version helper.
- The “starts with RS” heuristic is a protocol contract; any alternate framing would require changing this function.

Study notes:
- Factory and one-shot parse paths are both provided, which hints at support for incremental parsing as well as convenience parsing.
