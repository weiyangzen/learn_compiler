# Research: sources/bpftrace/src/globalvars.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/globalvars.h`
- Purpose: declares global-variable constants, config tables, named-parameter error types, and `GlobalVars`.
- Important symbols: `GLOBAL_VAR_CONFIGS` is the visible source of truth for known globals and their backing ELF section names; `GlobalVarValue` is a `variant<string,int64_t,uint64_t,bool>`; `UnknownParamError::hint()` renders help-oriented expected-option text.
- Dependencies: libbpf headers, `types.h`, `util/result.h`, cereal serialization hooks.
- Integration role: schema layer for runtime globals shared across codegen/resource analysis/load phases.
- Risks: `GLOBAL_VAR_CONFIGS` is a namespace-scope object in a header, so each TU gets its own internal copy; acceptable here but worth noting for size/init cost. `get_type()` is declared but not defined in the visible subset.
- Study notes: buffer globals intentionally omit `type` in the config table because their element layout is derived dynamically from resources/config rather than a scalar enum.
