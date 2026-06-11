# Research: sources/binutils-gdb/libctf/ctf-archive.c

Source group: `group-000513-ca6435c6962d`
Grouped report: `Docs/researches/groups/group-000513-ca6435c6962d_research.md`

## `sources/binutils-gdb/libctf/ctf-archive.c`
Purpose: Read, write, cache, iterate, and symbol-lookup CTF archives, including transparent handling of a single bare `ctf_dict_t` wrapped as an archive-like object.

- Important symbols:
  - Writers: `ctf_arc_write_fd`, `ctf_arc_write`, `arc_write_one_ctf`.
  - Open/close: `ctf_arc_bufopen`, `ctf_arc_open_internal`, `ctf_arc_close`, `ctf_arc_close_internal`.
  - Member access: `ctf_dict_open`, `ctf_dict_open_sections`, `ctf_archive_next`, `ctf_archive_iter`, `ctf_archive_raw_iter`.
  - Caching/lookup: `ctf_dict_open_cached`, `ctf_arc_lookup_symbol`, `ctf_arc_lookup_symbol_name`, `ctf_arc_lookup_enumerator_next`, `ctf_arc_flush_caches`.
  - Portability layer: `arc_mmap_header/file/writeout/unmap`, with `#ifdef HAVE_MMAP` fallback.
- Dependencies:
  - Uses archive/file layout types from `ctf-impl.h`, endian conversion from `ctf-endian.h`, and portability wrappers like `ctf_qsort_r`.
  - Relies on symbol/string sections (`ctf_sect_t`) and CTF open/write helpers such as `ctf_bufopen`, `ctf_write_thresholded`, `ctf_import`.
- Integration role:
  - Serializes multiple CTF dictionaries into one archive with sorted member table and unsorted name table.
  - Supports lazy member opening by name/offset and archive-wide caches for dicts and symbol ownership.
  - Imports parent dicts on demand for child CTFs.
- Risks:
  - Archive format handling depends on little-endian on-disk fields and manual offset math; corrupt input could stress unchecked size/offset relationships.
  - `ctfa_magic` is repurposed after mmap open to store mapped length for later unmap, which is clever but easy to misuse.
  - Cache entries use weak links (`enosym`, dict caches, symbol caches); invariants around refcounts and flush order matter.
  - Non-`mmap` fallback write loop appears to mix `headersz` and `count`, so it deserves careful review under partial-write conditions.
- Study notes:
  - The archive header stores absolute `ctfa_names` but member `ctf_offset` values are `ctfa_ctfs`-relative.
  - Parent skipping in `ctf_archive_next` is name-based (`_CTF_SECTION`), not flag-based.
