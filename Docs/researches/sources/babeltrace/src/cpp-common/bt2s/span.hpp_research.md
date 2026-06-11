# Research: sources/babeltrace/src/cpp-common/bt2s/span.hpp

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/bt2s/span.hpp`
Purpose: wraps vendored `span-lite` into the project namespace/configuration.

Important symbols/configuration: sets `span_FEATURE_MAKE_SPAN 1`; toggles `span_CONFIG_CONTRACT_LEVEL_ON/OFF` based on `BT_DEBUG_MODE`; re-exports `nonstd::span` and `nonstd::dynamic_extent` under `bt2s`.

Dependencies: `cpp-common/vendor/span-lite/span.hpp`.

Integration role: establishes a single project-wide span type and config surface, avoiding direct dependency on `std::span` availability.

Risks: contract checking behavior changes with build mode; this wrapper bakes compile-time configuration into all includers.

Study notes: this is a namespace and config shim, not an implementation file; ABI/behavior mostly comes from vendored `span-lite`.
