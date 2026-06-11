# Research: sources/binutils-gdb/gprofng/src/MachineModel.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/MachineModel.cc`
- Purpose: loads “machine model” definition files (`.ermm`) into the session and lists available models.
- Search/load behavior:
  - `find_mach_model()` looks in absolute path, current directory, `$HOME`, then install dir `../lib/analyzer/lib/machinemodels` under `run_dir`.
  - `load_mach_model()` strips `.ermm`, avoids reloading same model, can unload with empty name, parses file line-by-line, tokenizes quoted arguments, and currently accepts `INDXOBJDEF` plus comments.
  - unloading/remodeling removes memory objects previously associated with the old model via `MemorySpace`.
- Dependencies: `DbeSession`, `Command`, `Application`, `MemorySpace`, i18n, `read_line`, `parse_qstring`.
- Integration role: runtime extension point for custom index/memory-model definitions.
- Risks: parser is permissive but minimal; only a subset of commands is accepted, so malformed or unexpected directives fail at runtime with line-based diagnostics.
