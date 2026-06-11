# Research: sources/bpf-next/tools/lib/thermal/thermal_nl.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/thermal_nl.h`
Purpose: internal header for libthermal netlink plumbing and the opaque-ish `thermal_handler` definition. Important symbols: `struct thermal_handler`, `struct thermal_handler_param`, and the low-level `nl_*thermal*` function declarations. Dependencies/integration: included by all libthermal implementation files, not intended as the public API surface. Risks/study notes: include guard name `__THERMAL_H` is generic and could collide in a larger codebase, though no collision is visible here.
