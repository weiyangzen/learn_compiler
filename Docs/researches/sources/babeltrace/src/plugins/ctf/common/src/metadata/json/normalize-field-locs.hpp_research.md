# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/normalize-field-locs.hpp

Source group: `group-000030-e430fa74a781`
Grouped report: `Docs/researches/groups/group-000030-e430fa74a781_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/normalize-field-locs.hpp`
Purpose: declaration for field-location normalization.

Important symbols/configuration:
- `normalizeFieldLocs(Fc& scopeFc, Scope scope, const bt2c::Logger&)`.

Dependencies/integration:
- Works on mutable CTF IR scope field classes before later validation/resolution passes.

Risks/study notes:
- Header explicitly warns normalized locations may still be semantically invalid.
- Error model matches the rest of the JSON metadata pipeline: append causes, then throw `bt2c::Error`.
