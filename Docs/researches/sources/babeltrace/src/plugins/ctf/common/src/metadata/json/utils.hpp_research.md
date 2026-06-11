# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/utils.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/utils.hpp`
Purpose: shared inline helpers for JSON metadata parsing.

Important symbols/configuration:
- `attrsOfObj()`, `optStrOfObj()`, `rawIntValFromJsonIntVal()`, `scopeStr()`, `absFieldLocStr()`.
- `scopeStr()` centralizes human-readable scope names used across diagnostics.

Dependencies/integration:
- Included broadly across JSON parsing/validation code.
- Ties together JSON constants (`jsonstr::*`), CTF IR `Scope`, and libbabeltrace value wrappers.

Risks/study notes:
- `rawIntValFromJsonIntVal()` is lossy if caller chooses a too-small `ValT`; no range checking.
- `scopeStr()` aborts on unknown enum values, so enum evolution requires updates here.
