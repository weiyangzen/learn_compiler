# Research: sources/bpftrace/src/ast/passes/resource_analyser.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/resource_analyser.cpp`
- Purpose: computes runtime resource requirements from typed AST usage: maps, scratch buffers, async event metadata, string/call stack/map key buffers, named params, and per-call formatting descriptors.
- Important symbols: `ResourceAnalyser`, `resources()`, `update_map_info()`, `maybe_allocate_map_key_buffer()`, `uses_usym_table()`, `exceeds_stack_limit()`.
- Dependencies/integration: consumes `MapMetadata`, `NamedParamInfo`, `TypeMap`, `BPFtrace` config/feature state, and writes final `b.resources`; heavily tied to async event structs and map/value typing.
- Risks/study notes: analysis intentionally over-allocates in some cases (e.g. variable tracking) for robustness; special handling exists for sugared map ops, histogram/tseries detail consistency, and iter-probe `printf`; stack-limit decisions are configuration-driven (`on_stack_limit`) and affect scratch-buffer allocation strategy.
