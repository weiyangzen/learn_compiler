# Research: sources/binutils-gdb/gdb/compile/compile-object-load.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-object-load.c`
- Purpose: loads the compiled object into inferior memory, relocates sections, resolves external references, inspects generated symbols/types, and prepares run-time state.
- Important symbols: `munmap_list` tracks inferior mmaps for cleanup; `setup_sections_data` packs allocatable sections by protection/alignment; `compile_object_load` is the main entrypoint.
- Loader behavior: opens the `.o` with BFD, lays out sections, adds an objfile for symbols, verifies `_gdb_expr` signature against scope, resolves symbol-table externals via minimal symbols, copies relocated section contents into inferior memory, allocates/register-populates the `__gdb_regs` block, and optionally allocates print-output storage.
- Print-value plumbing: `get_out_value_type` introspects emitted local symbols `__gdb_expr_val` and `__gdb_expr_ptr_type` to decide whether address mode works or whether the caller must regenerate in value mode for arrays.
- Dependencies/integration: tightly coupled to generated wrapper conventions from `compile-c-support.c`, BFD linker callbacks, inferior mmap/write APIs, and `compile_object_run`.
- Risks/study notes: missing relocations are fatal after warnings; object signature checks are strict; `.TOC.` and `_GLOBAL_OFFSET_TABLE_` receive architecture-specific fixups; loader returns `NULL` only for the array/address-mode retry path.
