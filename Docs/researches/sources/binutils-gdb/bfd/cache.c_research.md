# Research: sources/binutils-gdb/bfd/cache.c

Source group: `group-000088-c1705499372f`
Grouped report: `Docs/researches/groups/group-000088-c1705499372f_research.md`

## `sources/binutils-gdb/bfd/cache.c`
- Purpose: file-descriptor cache for BFD objects, implementing an LRU of open files plus cache-backed `bfd_iovec` methods.
- Important symbols/configuration: `enum cache_flag`; `bfd_cache_max_open`; globals `max_open_files`, `open_files`, `bfd_last_cache`; list helpers `insert`, `snip`; close/open helpers `bfd_cache_delete`, `close_one`, `_bfd_open_file_unlocked`; cache iovec methods `cache_bread`, `cache_bwrite`, `cache_bseek`, `cache_bstat`, `cache_bmmap`; public APIs `bfd_cache_init`, `bfd_cache_close`, `bfd_cache_close_all`, `bfd_cache_set_uncloseable`, `bfd_cache_size`.
- Dependencies: BFD global lock API (`bfd_lock`/`bfd_unlock`), stdio/`fcntl`/`mmap`, platform rlimit/sysconf, `_bfd_real_fopen` from `bfdio.c`, private cache macros in `libbfd.h`.
- Integration role: lets BFD scale past OS fd limits by reopening files on demand while preserving logical file position in `abfd->where`. It also protects `bfd_check_format_matches` by temporarily removing active files from the closeable LRU list.
- Risks: correctness depends on `abfd->where` staying accurate; `possibly_cached` forbids in-memory and non-thin archive members; reopening failures are downgraded into diagnostics via `_bfd_error_handler`; multi-thread safety relies entirely on the global recursive lock callbacks installed elsewhere.
- Study notes: understand the circular LRU anchored by `bfd_last_cache`, then `_bfd_open_file_unlocked`/`bfd_cache_lookup_worker`. The “uncloseable during format matching” path is important for race avoidance.
