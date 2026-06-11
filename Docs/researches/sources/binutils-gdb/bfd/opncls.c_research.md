# Research: sources/binutils-gdb/bfd/opncls.c

Source group: `group-000143-dabacf36dca3`
Grouped report: `Docs/researches/groups/group-000143-dabacf36dca3_research.md`

## `sources/binutils-gdb/bfd/opncls.c`
Purpose: Core BFD lifecycle and file-opening/closing implementation. It creates `bfd` objects, binds them to files/streams/custom I/O, manages in-memory BFDs, and implements separate-debug-file discovery utilities.

Important symbols/configuration:
- Allocation/lifecycle: `_bfd_new_bfd`, `_bfd_new_bfd_contained_in`, `_bfd_delete_bfd`, `_bfd_free_cached_info`.
- Open APIs: `bfd_fopen`, `bfd_openr`, `bfd_fdopenr`, `bfd_fdopenw`, `bfd_openstreamr`, `bfd_openr_iovec`, `bfd_openw`, `bfd_create`.
- In-memory conversion: `bfd_make_writable`, `bfd_make_readable`.
- Close APIs: `bfd_close`, `bfd_close_all_done`, `_maybe_make_executable`.
- Custom iovec support: `struct opncls`, `opncls_iovec`, plus `opncls_bread/bseek/bclose/...`.
- Debug link/build-id utilities: `bfd_calc_gnu_debuglink_crc32`, `bfd_get_debug_link_info`, `bfd_get_alt_debug_link_info`, `bfd_follow_gnu_debuglink`, `bfd_follow_gnu_debugaltlink`, `bfd_follow_build_id_debuglink`, `bfd_create_gnu_debuglink_section`, `bfd_fill_in_gnu_debuglink_section`.
- Filename mutator: `bfd_set_filename`.
- Object-only extraction: `bfd_extract_object_only_section`.

Dependencies:
- Core BFD internals, objalloc allocator, libiberty helpers, ELF backend hook access via `elf-bfd.h`.
- Host filesystem/process APIs (`fopen`, `fdopen`, `fcntl`, `chmod`, `stat`, temp files, symlink resolution).

Integration role:
- This is foundational infrastructure used by nearly every BFD consumer and backend.
- It abstracts multiple backing stores: normal files, caller-owned fds, stdio streams, custom read-only transports, and synthetic in-memory BFDs.
- It also centralizes debug companion file resolution logic, using `.gnu_debuglink`, `.gnu_debugaltlink`, and `.note.gnu.build-id`.

Risks:
- Cacheability and renaming are subtle: `bfd_set_filename` intentionally disables caching or errors if a cached-closed BFD would become unreopenable.
- `bfd_make_readable` reuses the same object after writing and resets a large amount of state; any forgotten field can cause stale-state bugs.
- `find_separate_debug_file` does a lot of path construction and relies on external filesystem state; portability and path semantics matter.
- The custom iovec open path does not call `bfd_cache_init`, unlike normal open paths; callers should understand the narrower contract.

Study notes:
- The file has two distinct concerns: lifecycle/I/O plumbing and separate-debug-file discovery.
- The iovec path is the cleanest place to study how BFD decouples object logic from actual storage.
