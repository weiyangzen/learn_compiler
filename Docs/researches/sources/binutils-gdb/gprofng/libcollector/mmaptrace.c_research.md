# Research: sources/binutils-gdb/gprofng/libcollector/mmaptrace.c

Source group: `group-000462-59448436e022`
Grouped report: `Docs/researches/groups/group-000462-59448436e022_research.md`

## `sources/binutils-gdb/gprofng/libcollector/mmaptrace.c`
- Purpose: tracks process memory mappings and dynamic code objects, emitting `map`/`unmap` XML events and writing dynamic code bytes plus metadata into a separate `dyntext` file.
- Important symbols: `MapInfo`/`NameInfo` linked lists, `mmaps` current-state list, `map_hndl` output handle, `dyntext_fname`, `mapcache`, `maptext`, `mmap_mode`, `mmap_initted`, reentrance counter, and versioned `__real_dlopen*`/`__real_dlclose*`/`__real_mmap*`/`__real_munmap`.
- Dependencies/configuration: parses `/proc/self/maps`; depends on collector handle/file APIs, `memmgr`, ELF structs, `dlsym`/`dlvsym`/`dlinfo`, and collector-side hook `__collector_heap_record`; uses `SP_MAP_FILE`, `SP_DYNTEXT_FILE`, `__collector_exp_dir_name`, and experiment state checks.
- Integration role: installed by `__collector_ext_mmap_install()`, updated on startup, explicit side-door calls, and `dlopen`/`dlclose`; also exports `collector_func_load/unload` for runtime-defined functions and informs unwinding/symbolization via `__collector_check_segment*`.
- Risks: `/proc/self/maps` parsing is manual and Linux-specific; `update_map_segments()` skips work if `map_lock` is busy, so events can lag; `checksum_mapname()` is effectively a stub for executable segments; caching of vsyscall/dynfunc data is capped by `MAXVSYSFUNCS`/`MAXDYN`; `process_vsyscall_page()` walks in-memory ELF data directly and assumes accessible auxiliary vector data.
- Study notes: `init_mmap_intf()` is ABI-sensitive because it resolves multiple GLIBC symbol versions; `gprofng_dlopen()` handles `$ORIGIN` rewriting and search-path fallback; `__collector_int_func_load()` writes a binary record stream (`DT_header`, `DT_code`, `DT_srcfile`, `DT_ltable`) to `dyntext`.
