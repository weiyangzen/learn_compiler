# Research: sources/gcc/gcc/lto/lto.h

## Purpose
`lto.h` is the central declaration header for GCC's LTO object-file and top-level driver interfaces. It defines the basic file/section bookkeeping structures and exposes the cross-module entry points used by the LTO reader, writer, and driver layers.

## Important APIs/Data Structures
- `struct lto_file`
  - `const char *filename`
  - `off_t offset`

This represents a real object file or an object embedded inside an archive.

- `struct lto_section_slot`
  - `const char *name`
  - `off_t start`
  - `size_t len`
  - `struct lto_section_slot *next`

This is the per-section metadata node used to describe serialized LTO sections inside an object.

- `struct lto_section_list`
  - `first`
  - `last`

Simple linked-list wrapper for section-slot accumulation.

- Driver-facing declarations:
  - `lto_eh_personality`
  - `lto_main`
  - `lto_read_all_file_options`
  - `lto_option_lang_mask`
- Object-backend declarations:
  - `lto_obj_file_open`
  - `lto_obj_file_close`
  - `lto_obj_build_section_table`
  - `lto_obj_create_section_hash_table`
  - `lto_obj_begin_section`
  - `lto_obj_append_data`
  - `lto_obj_end_section`
  - `lto_set_current_out_file`
  - `lto_get_current_out_file`
- Shared globals:
  - `resolution_file_name`
  - `lto_link_dump_id`
  - `decl_merge_dump_id`
  - `partition_dump_id`

## Control Flow
The header is declarative, but it defines the expected handoff sequence for LTO I/O:
1. Open an `lto_file`.
2. Build or create section tables.
3. Select a current output file.
4. Begin, append to, and end named LTO sections.
5. Close the file and clear the current-output context.

At the driver layer, callers eventually enter through `lto_main`, which uses these interfaces to coordinate reading and writing.

## Dependencies
- GCC `tree` type for EH-personality declarations.
- Hash table type `htab_t` for section lookup.
- Platform file-offset support via `off_t`.
- Backend-specific implementations in `lto-elf.c` or `lto-coff.c`.

## Integration Points
- `lto.cc` includes this header and uses the object-file APIs while streaming WPA partition outputs.
- Format-specific object backends implement the low-level functions declared here.
- Symbol-table and streamer code depend on the dump IDs and option helpers exposed by this header.
- Archive-member support through `lto_file.offset` ties the LTO front end to linker/archive input handling.

## Risks
- The interfaces expose raw pointers and manual lifetime management; callers must free both `lto_file` storage and any filename ownership according to backend behavior.
- The `current out file` setter/getter is global mutable state, so incorrect nesting or missed resets can misdirect output.
- Section lists use simple linked structures with no ownership wrapper, which keeps the interface lightweight but error-prone.

## Test/Build Signals
- Compile-time linkage is the first signal: any backend mismatch between `lto.h` and `lto-elf.c`/`lto-coff.c` will surface quickly.
- Callers in `lto.cc` treat open/write/list failures as fatal, so integration failures around object I/O are visible immediately.
- The exported dump IDs indicate that multiple LTO phases expect coordinated dump registration, which is a useful runtime signal when debugging or validating a build.
