# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/metadata-stream-parser.hpp`
Purpose: abstract base API for incremental metadata-stream parsers.

Important symbols/configuration:
- `MetadataStreamMajorVersion { V1, V2 }`.
- `MetadataStreamParser::ParseRet` bundles `traceCls`, metadata UUID, and version.
- `parseSection()` calls subclass `_parseSection()` then `_finalizeTraceCls()`.
- Protected state: `_mTraceCls`, `_mMetadataStreamUuid`, `_selfComp()`.

Dependencies/integration:
- Shared by CTF 1 and CTF 2 concrete parsers.
- Couples parser behavior to `ClkClsCfg` and optional `bt2::SelfComponent` for final lib translation.

Risks/study notes:
- Finalization is not optional; subclass parsers only build/update CTF IR, while base class handles the important normalization/translation steps afterward.
- `_mAdjustedClkClasses` prevents repeated clock adjustments across incremental sections.
