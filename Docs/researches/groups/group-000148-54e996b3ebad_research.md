## `sources/binutils-gdb/bfd/section.c`
Purpose: core BFD section-management implementation. It documents the `asection` ABI-facing structure and then implements section lookup/creation, section iteration, read/write front-ends, global pseudo-sections, and sanity checks around section sizes and contents.

Important symbols/configuration:
- `asection` is the central per-section record: name/list links, ids/indexes, `flags`, VMA/LMA, `size`/`rawsize`/`compressed_size`, `output_offset`/`output_section`, relocation pointers/count, alignment, file positions, `contents`, line info, ownership, linker bookkeeping, compression state, and packed booleans.
- Section flags are a large bitfield contract (`SEC_ALLOC`, `SEC_LOAD`, `SEC_RELOC`, `SEC_HAS_CONTENTS`, `SEC_LINK_ONCE`, `SEC_MERGE`, `SEC_GROUP`, etc.). Several bits are target-specific aliases sharing the same numeric value, so interpretation depends on backend/flavour.
- `_bfd_std_section[]` plus `global_syms[]` define the four global pseudo-sections: `*COM*`, `*UND*`, `*ABS*`, `*IND*`. Helpers like `bfd_is_abs_section`, `bfd_is_const_section`, and `discarded_section` encode common tests.
- `bfd_section_hash_newfunc` initializes hash entries whose payload is an embedded `asection`.
- `_bfd_generic_new_section_hook` creates the section symbol (`BSF_SECTION_SYM`) for newly created sections.
- `bfd_section_init` assigns global id/index/owner, calls the backend `_new_section_hook`, increments counts, and appends to the BFD section list.

Dependencies and integration role:
- Depends on `bfd.h`, `libbfd.h`, `bfdlink.h`, and backend dispatch through `BFD_SEND`.
- Integrates section storage with the BFD-wide section hash table and linked list (`abfd->sections`, `section_htab`).
- Front-end APIs:
  - lookup: `bfd_get_section_by_name`, `bfd_get_next_section_by_name`, `bfd_get_linker_section`, `bfd_get_section_by_name_if`
  - creation: `bfd_make_section_*`, `bfd_get_unique_section_name`
  - traversal: `bfd_map_over_sections`, `bfd_sections_find_if`
  - mutation: `bfd_set_section_flags`, `bfd_rename_section`, `bfd_set_section_size`
  - I/O: `bfd_set_section_contents`, `bfd_get_section_contents`, `bfd_malloc_and_get_section`
- `bfd_set_section_contents` and `bfd_get_section_contents` are policy wrappers around backend hooks: they enforce flags, bounds, writeability/readability, in-memory handling, and zero-fill semantics for constructor or no-content sections.
- `bfd_section_size_insane` is a defensive validation layer for section-on-disk bounds, including special handling for compressed sections and linker-created/no-content sections.

Risks:
- `bfd_section_init` acquires `bfd_lock()` but has early `return NULL` paths before `bfd_unlock()`. In this visible code, backend hook failure would leak the lock.
- `bfd_make_section_anyway_with_flags` manually splices duplicate-name hash entries into `root.next`; callers must use the provided traversal helpers, not assume a single hash entry per name.
- `bfd_rename_section` rewrites hash membership in place; stale external pointers to old names are not tracked here.
- `bfd_get_section_contents` silently zero-fills constructor/no-content sections, which is intentional but easy for callers to misread as real file contents.
- `bfd_section_size_insane` uses a heuristic for compressed data (`uncompressed <= 10 * file_size`); this is protective, not a formal format guarantee.

Study notes:
- Treat `asection` as both public data model and linker/backend scratch space; many fields are only valid in specific phases.
- The section hash table returns the most recently created same-name section first; duplicates are first-class.
- Output mapping is split between `output_section` and `output_offset`; many linker behaviors hinge on those two fields.
- “Octets” vs “bytes” matters: `size` is in octets, while `output_offset` is in target bytes.

## `sources/binutils-gdb/bfd/simple.c`
Purpose: lightweight helper for clients that want relocated contents of one section without driving the full linker. It builds just enough linker state to reuse generic relocation machinery.

Important symbols/configuration:
- Dummy callback set: `simple_dummy_warning`, `simple_dummy_undefined_symbol`, `simple_dummy_reloc_overflow`, `simple_dummy_multiple_definition`, etc. They intentionally swallow linker diagnostics.
- `saved_output_info` / `saved_offsets` snapshot per-section `output_offset` and `output_section`.
- `simple_save_output_info` resets debug sections, or sections lacking an output section, so relocation uses section-relative offsets (`output_offset = 0`, `output_section = section`).
- `simple_restore_output_info` restores those fields afterward.
- `bfd_simple_get_relocated_section_contents` is the main entry point.

Dependencies and integration role:
- Includes `bfdlink.h` and `genlink.h`; relies on generic linker helpers:
  - `_bfd_generic_link_hash_table_create`
  - `bfd_generic_link_read_symbols`
  - `_bfd_generic_link_get_symbols`
  - `bfd_get_relocated_section_contents`
  - `_bfd_generic_link_hash_table_free`
- It forges a minimal `bfd_link_info`, `bfd_link_order`, and callback table, then calls the normal relocation path on a single indirect link order targeting `sec`.
- If the file is not a relocatable object (`HAS_RELOC` set, but not `EXEC_P`/`DYNAMIC`) or the section lacks `SEC_RELOC`, it falls back to `bfd_get_full_section_contents` with no relocation.
- Temporarily nulls `abfd->link.next` and sets `link_info.input_bfds = abfd` so the generic linker sees a one-object input list.

Risks:
- This function mutates shared `abfd` and section state (`abfd->link.next`, `output_section`, `output_offset`) during execution; it is not reentrant or thread-safe.
- All relocation warnings/errors are dropped by the dummy callbacks, so callers only get fatal failure vs success, not detailed relocation diagnostics.
- The save/restore array is indexed by `section->index`; correctness depends on indices matching `abfd->section_count` and remaining stable during the call.
- Uses plain `malloc`/`free` for temporary state rather than BFD allocators; lifetime is local, but allocation failure just returns `NULL`.

Study notes:
- The DWARF-specific comment explains the main semantic trick: debug relocations often need offsets relative to the original object’s sections, not final linked output positions.
- The function is a wrapper around normal linker relocation, not a separate relocation engine.
- The temporary single-element link graph and synthetic indirect `bfd_link_order` are the minimum structures needed to reuse the generic relocation path.
