# Research: sources/bpf-next/tools/tracing/rtla/src/osnoise.h

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/osnoise.h`
- Purpose: osnoise-specific public API and parameter types.
- Important symbols/config: `enum osnoise_mode`, `struct osnoise_params`, init-value sentinels `OSNOISE_OPTION_INIT_VAL` and `OSNOISE_TIME_INIT_VAL`, exported tool-op instances.
- Dependencies/integration: extends `common_params` with osnoise runtime/period/threshold fields and exposes core lifecycle/config functions to other rtla code.
- Risks/study notes: sentinel values are semantically overloaded as both “unset” and “error,” which is convenient but easy to misuse when adding new callers.
