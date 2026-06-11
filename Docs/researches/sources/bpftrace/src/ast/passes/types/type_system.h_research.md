# Research: sources/bpftrace/src/ast/passes/types/type_system.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/passes/types/type_system.h`
- Purpose: declares pass state for external type metadata.
- Important symbols: `TypeMetadata : State<"type-metadata">` with `btf::Types global`, plus `CreateTypeSystemPass()` and `CreateDumpTypesPass()`.
- Dependencies: BTF type container and pass manager.
- Integration role: central shared state between BTF-loading and later type resolution.
- Risks: the comment explicitly says this is currently global, not per-probe; probe-specific typing extensions would need structural changes.
