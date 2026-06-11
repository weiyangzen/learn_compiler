# Research: sources/bpftrace/src/ast/passes/resolve_imports.h

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/resolve_imports.h`
- Purpose: declares import-state containers and import APIs.
- Important symbols: `LoadedObject`, `ExternalObject`, `ScriptObject`, `Imports`, plus root/statement import pass factories.
- Integration role: central state passed between import-related passes and later consumers compiling C sources/objects/scripts.
- Study note: `LoadedObject` abstracts owned vs embedded data with `string_view`/`string` variant; `ExternalObject` keeps filesystem path for linker use.
