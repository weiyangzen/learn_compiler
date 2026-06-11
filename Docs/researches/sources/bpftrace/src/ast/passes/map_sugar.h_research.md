# Research: sources/bpftrace/src/ast/passes/map_sugar.h

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/map_sugar.h`
- Purpose: declares map-sugar metadata and pass entrypoints.
- Important symbols: `MapMetadata` stores `scalar` classification plus deferred error-node sets (`bad_scalar_access`, `bad_iterator`, etc.), and helper accessors for rewrite-function sets.
- Integration role: shared state consumed later by resource analysis and likely later validators.
- Study note: deferred error tracking is explicit design to avoid reporting errors on compile-time-pruned branches.
