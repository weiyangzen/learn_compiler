# Research: sources/gcc/gcc/lto/lto-object.cc

## Purpose
`lto-object.cc` is the thin object-file adapter between GCC LTO code and the generic `simple-object` library. It opens LTO-bearing object files, indexes LTO sections by name, preserves merged object attributes for later output files, and provides the section-write callbacks that `lang_hooks` uses when emitting new LTO objects.

## Important APIs/data structures
- `struct lto_simple_object` extends the base `lto_file` with:
  - `fd`
  - `simple_object_read *sobj_r`
  - `simple_object_write *sobj_w`
  - `simple_object_write_section *section`
- `saved_attributes` caches merged `simple_object_attributes` from earlier input files so newly written output files match the input object format/attributes.
- Reader-side APIs:
  - `lto_obj_file_open`
  - `lto_obj_file_close`
  - `lto_obj_build_section_table`
- Section enumeration support:
  - `struct lto_obj_add_section_data`
  - `lto_obj_add_section`
- Writer-side APIs:
  - `lto_set_current_out_file`
  - `lto_get_current_out_file`
  - `lto_obj_begin_section`
  - `lto_obj_append_data`
  - `lto_obj_end_section`

## Control flow
`lto_obj_file_open` parses optional `@offset` suffixes on filenames, allocates an `lto_simple_object`, opens the underlying file descriptor, and chooses either read or write setup. In read mode it starts a `simple_object` read anchored at the LTO segment, fetches object attributes, and merges them into the process-global `saved_attributes`. In write mode it requires that `saved_attributes` already exist, then starts a `simple_object` writer configured to reproduce the input object format.

`lto_obj_build_section_table` is the main reader helper after open. It creates a section-name hash table with `lto_obj_create_section_hash_table`, then asks `simple_object_find_sections` to enumerate object sections. The callback `lto_obj_add_section` filters by `section_name_prefix`, records file-relative offsets/lengths in `lto_section_slot` entries, and optionally threads them into a linked list preserving linker order.

For output, callers set a process-global current file with `lto_set_current_out_file`. `lto_obj_begin_section` opens a new write section on that file using pointer-size-based alignment, `lto_obj_append_data` streams bytes into it, and `lto_obj_end_section` closes the logical section by clearing the current section pointer. `lto_obj_file_close` finalizes any writer with `simple_object_write_to_file` or releases a reader, then closes the descriptor.

## Dependencies
- `simple-object.h` provides the actual object-format abstraction for reading/writing sections and attributes.
- `lto.h` and `lto-section-names.h` provide the `lto_file` base type and segment/prefix names.
- The section hash-table constructor lives in `lto-common.cc`.
- Diagnostics use GCC’s `fatal_error` / `error` infrastructure.

## Integration points
- `lto-common.cc` uses `lto_obj_file_open`, `lto_obj_build_section_table`, and `lto_obj_file_close` to load object contents.
- `lto-lang.cc` installs `lto_obj_begin_section`, `lto_obj_append_data`, and `lto_obj_end_section` into `lang_hooks` so backend output can emit LTO sections through this adapter.
- The global `saved_attributes` mechanism ensures that newly written LTO objects stay compatible with the format characteristics observed from the input objects.

## Risks
- `saved_attributes` is process-global and intentionally never cleared. That is convenient for a compiler process that stays within one object-format universe, but it makes reuse assumptions explicit and would be fragile in mixed-format scenarios.
- Write mode hard-asserts that `saved_attributes` already exist, so callers must have opened at least one readable input object before emitting output.
- Section filtering depends on `section_name_prefix`; incorrect prefix state would silently skip relevant sections or include wrong ones.
- `current_out_file` is global mutable state, which is simple but not thread-safe.

## Test/build signals
- Reader and writer failures are surfaced with precise diagnostics from `simple_object` plus `errno`, making format and I/O problems visible quickly.
- Successful enumeration of LTO-prefixed sections and later successful emission/finalization of output objects are the main functional signals for this adapter.
- The duplicate-section error in `lto_obj_add_section` is an explicit integrity check on object layout.
