# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-metadata-stream-parser.cpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-metadata-stream-parser.cpp`
- Purpose: Parses a CTF 2 metadata stream encoded as a JSON text sequence into a `TraceCls` plus clock/data-stream/event-record classes, with scope/role validation.
- Important symbols: `parse()`, `_parseFragments()` using ASCII RS (`0x1e`) framing, `_handleFragment()` dispatch, `_handleFcAliasFragment()`, `_handleTraceClsFragment()`, `_handleClkClsFragment()`, `_handleDataStreamClsFragment()`, `_handleEventRecordClsFragment()`, `_scopeFcOfJsonVal()`, and validators for packet-header roles and clock-timestamp-role legality.
- Dependencies: Uses the base `MetadataStreamParser`, JSON parser/validator machinery, `Ctf2FcBuilder`, `fcsWithRole`, `normalizeFieldLocs`, `resolveFcsWithIntSel`, `validateScopeFcRoles`, and many logging/error helpers.
- Integration role: This is the high-level CTF 2 ingestion pipeline. It assembles fragmented metadata, resolves cross-fragment references (clock class IDs, data-stream class IDs, aliases), normalizes field locations, resolves integer-selector field classes, and enforces role placement rules before decoders ever see the IR.
- Risks: The parser assumes complete fragments per `parseSection()` call; fragment splitting is not incremental JSON parsing. Many semantic checks depend on prior normalization/resolution passes, so bad metadata may travel some distance before failing. Custom clock origins rely on assertions that `name` and `uid` exist.
- Study notes: The parser auto-creates a default trace class when a data-stream/event fragment appears before an explicit trace-class fragment. Packet magic validation is strict: first member of packet-header struct, fixed-length unsigned integer, 32 bits, and unique.
