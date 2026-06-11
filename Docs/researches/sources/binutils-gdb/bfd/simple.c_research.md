# Research: sources/binutils-gdb/bfd/simple.c

Source group: `group-000148-54e996b3ebad`
Grouped report: `Docs/researches/groups/group-000148-54e996b3ebad_research.md`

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
