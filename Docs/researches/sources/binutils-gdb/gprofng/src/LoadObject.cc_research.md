# Research: sources/binutils-gdb/gprofng/src/LoadObject.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/LoadObject.cc`
- Purpose: implements `LoadObject`, the core binary/load-module container responsible for ELF/debug-info access, function lookup, symbol post-processing, and cross-experiment comparison.
- Important behavior:
  - creation/setup: `create_item`, constructor, `set_name`, path/runtime-path/checksum handling.
  - binary/debug loading: `get_elf()`, `openDebugInfo()`, `read_stabs()`, `sync_read_stabs()`; supports ELF, GNU debug files, archive-contained objects, and Java class-file fallback.
  - symbol organization: `functions`, per-load-object/module collections, hash tables for fast `find_function()`/`find_dbeinstr()`.
  - post-processing: sorts functions, resolves aliases for same-address symbols (`fixFuncAlias`), and runs `Function::findDerivedFunctions()`.
  - gap filling: `find_function(uint64_t)` synthesizes `<static>@...` functions for address ranges not covered by symbols.
  - comparison: `get_comparable_objs()` and `get_comparable_Module()` match load objects/modules across experiment groups.
- Dependencies: `Elf`, `Stabs`, `Module`, `Function`, `DbeFile`, `ExpGroup`, `Application`, `DbeSession`.
- Integration role: binary-tooling hub for symbolization and source/disassembly mapping.
- Risks:
  - heavy reliance on global session/application state and side-effectful lazy initialization;
  - comparison/module maps use basename fallbacks, which can create ambiguities;
  - synthesized static functions can hide symbol gaps but may blur true binary boundaries.
