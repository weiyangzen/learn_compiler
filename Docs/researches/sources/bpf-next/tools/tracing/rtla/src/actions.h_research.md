# Research: sources/bpf-next/tools/tracing/rtla/src/actions.h

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/actions.h`
- Purpose: type definitions and public API for rtla action handling.
- Important symbols/config: `enum action_type`, tagged-union `struct action`, growable `struct actions`, `for_each_action` iterator macro.
- Dependencies/integration: exposes `tracefs_instance *trace_output_inst` as the external dependency needed by trace-saving actions.
- Risks/study notes: union fields are type-dependent and require disciplined initialization; `present[]` is used as a coarse feature bitmap by higher-level flow.
