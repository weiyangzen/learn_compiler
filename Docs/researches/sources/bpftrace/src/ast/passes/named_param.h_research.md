# Research: sources/bpftrace/src/ast/passes/named_param.h

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/named_param.h`
- Purpose: declares named-parameter pass output.
- Important symbols: `NamedParamInfo` with `defaults` and `map_val_types`, plus `CreateNamedParamsPass()`.
- Integration role: state carrier between AST rewriting and later resource/codegen stages.
- Study note: map value typing is tracked separately from default metadata.
