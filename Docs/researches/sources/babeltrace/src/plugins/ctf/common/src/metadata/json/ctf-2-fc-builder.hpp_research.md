# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-fc-builder.hpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-fc-builder.hpp`
- Purpose: Declares the `Ctf2FcBuilder` façade and its alias map.
- Important symbols: `buildFcFromJsonVal()`, `addFcAlias()`, `_aliasedFc()`, `_fcFromJsonArrayFc()`, `_fcFromJsonStructFc()`, `_fcFromJsonOptionalFc()`, `_fcFromJsonVariantFc()`, `_mFcAliases`, and `_mLogger`.
- Dependencies: Depends on JSON value/location utilities, logging, and `../ctf-ir.hpp`.
- Integration role: Provides a stateful helper that the metadata-stream parser reuses across fragments so field-class aliases declared earlier remain available later.
- Risks: Alias storage is by `unique_ptr`, so builder state is non-copyable by design; callers must keep one long-lived builder for a stream if they need alias continuity.
- Study notes: The interface surface is intentionally small; all JSON-shape branching is hidden in the `.cpp`.
