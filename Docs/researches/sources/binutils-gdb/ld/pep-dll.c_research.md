# Research: sources/binutils-gdb/ld/pep-dll.c

Source group: `group-000497-34f62d73d7ac`
Grouped report: `Docs/researches/groups/group-000497-34f62d73d7ac_research.md`

## `sources/binutils-gdb/ld/pep-dll.c`
Macro-renaming layer that reuses `pe-dll.c` for PE+ targets. It sets PE+ mode and remaps all exported globals/functions from `pe_*` to `pep_*` before including the shared source.

Important symbols/configuration:
- Defines `COFF_IMAGE_WITH_PE`, `COFF_WITH_PE`, and `pe_use_plus`.
- Renames global config/state (`pe_def_file` -> `pep_def_file`, etc.).
- Renames public entry points (`pe_dll_build_sections` -> `pep_dll_build_sections`, etc.).

Dependencies are entirely on `pe-dll.c`; this file exists to compile a second namespaced copy with PE+ semantics such as 64-bit import table sizes and different relocation handling.

Integration role: avoids source duplication while producing separate PE and PE+ implementations for the linker.

Risks:
- Textual inclusion plus macro renaming is fragile; any new symbol added to `pe-dll.c` must be mirrored here if it should be namespaced.
- Behavior differences are compile-time, so debugging requires remembering which macros are active in the included body.

Study notes: read this as build scaffolding. Real logic remains in `pe-dll.c`, with `#ifdef pe_use_plus` branches controlling PE+ behavior.
