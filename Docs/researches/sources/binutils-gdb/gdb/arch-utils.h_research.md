# Research: sources/binutils-gdb/gdb/arch-utils.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch-utils.h`
- Purpose: public declarations/templates for architecture utility helpers and default `gdbarch` method implementations.
- Important symbols: `bp_manipulation`/`bp_manipulation_endian` templates for breakpoint-kind helpers, `core_file_exec_context`, declarations for almost all `default_*`/`generic_*` functions, selection helpers (`selected_byte_order`, `selected_architecture_name`).
- Dependencies/integration: depends on `gdbarch.h`, `gdbsupport/environ.h`, `filenames.h`; consumed by target-dependent code to reuse standard hook behavior.
- Risks: API surface is broad and loosely typed around conventions; several declarations expose legacy behavior or “default success” semantics that can hide missing target support.
- Study notes: header is the map for which `gdbarch` hooks have reusable defaults versus which targets are expected to specialize.
