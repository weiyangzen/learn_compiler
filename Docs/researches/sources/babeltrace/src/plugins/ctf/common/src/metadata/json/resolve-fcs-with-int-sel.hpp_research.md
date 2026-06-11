# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/resolve-fcs-with-int-sel.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/resolve-fcs-with-int-sel.hpp`
Purpose: declaration for the selector-type resolution pass.

Important symbols/configuration:
- `resolveFcsWithIntSel(...)` mirrors `keyFcTypes()`’s contextual arguments.

Dependencies/integration:
- Intended after field-location normalization and before translation to libbabeltrace2 field classes.

Risks/study notes:
- Header documents that dynamic-length validation is bundled into this pass through `keyFcTypes()` preconditions.
