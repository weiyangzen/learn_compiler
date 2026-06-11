# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser-utils.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser-utils.hpp`
Purpose: public declarations for metadata-parser version detection and parser construction.

Important symbols/configuration:
- Declares overloads based on explicit version or raw buffer.
- Declares `parseMetadataStream(...)` returning `MetadataStreamParser::ParseRet`.

Dependencies/integration:
- Used by code that does not want direct knowledge of CTF 1 vs CTF 2 parser classes.

Risks/study notes:
- Header documentation ties version detection directly to the first byte of the buffer for buffer-based overloads.
