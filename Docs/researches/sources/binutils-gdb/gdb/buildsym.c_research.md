# Research: sources/binutils-gdb/gdb/buildsym.c

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/buildsym.c`
- Purpose: implements `buildsym_compunit`, the mutable builder that turns debug-reader events into GDB `compunit_symtab`, per-subfile line tables, and a shared `blockvector`.
- Important symbols:
  - `pending_block`: singly linked list node used until final `blockvector` assembly.
  - `finish_block_internal`: central block finalizer; builds `block`/`global_block`, installs symbol dictionaries, infers missing function parameter types from argument symbols, patches bad ranges, wires superblocks, and attaches `using` directives.
  - `make_blockvector`: copies pending blocks into final order, optionally builds an `addrmap_fixed` for non-contiguous blocks, and validates sort order.
  - `start_subfile`, `record_line`, `watch_main_source_file_lossage`: manage per-source-file identity, line tables, and a recovery path when debug info names the main file inconsistently.
  - `end_compunit_symtab_*`: two-phase finalization allowing callers to inspect/modify the static block before the CU is fully committed.
- Dependencies/configuration: depends heavily on GDB symbol/runtime infrastructure (`objfile`, `symtab`, `block`, `dictionary`, `macrotab`, `complaints`, `gdbarch`), and on obstack allocation for lifetime management tied to the objfile.
- Integration role: this is the bridge between symbol readers and GDB’s internal lookup structures; it also handles expandable dictionaries for reopenable/type-only symtabs.
- Risks:
  - Ordering assumptions are delicate: pending blocks are reverse-copied, later sorted for reordered executables, and depend on stable ordering for inline caller/callee relationships.
  - Multiple silent repair paths (`complaint` + patching bad ranges, aliasing main subfile) indicate GDB tolerates malformed debug info; correctness can degrade quietly rather than fail hard.
  - `record_line` deletes same-PC empty lines before end-of-sequence markers; that improves breakpoint semantics but intentionally drops some source locations.
- Study notes: trace lifecycle in this order: constructor -> `start_subfile`/symbol accumulation -> `push_context`/`pop_context` -> `end_compunit_symtab_get_static_block` -> `end_compunit_symtab_from_static_block`. The `augment_type_symtab` path is separate and only appends file/global symbols into existing expandable blocks.
