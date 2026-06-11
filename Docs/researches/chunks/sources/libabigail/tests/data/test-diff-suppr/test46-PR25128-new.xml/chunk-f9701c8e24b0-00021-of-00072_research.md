## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is a partial `libabigail` ABI XML corpus, not executable code. It records exported ELF symbols, type graphs, source file paths, line/column locations, visibility, binding, sizes, and `type-id` references for an Android common-mainline kernel build. It is test data under `test-diff-suppr`, likely consumed by ABI comparison/suppression tests around PR25128.

Important visible coverage is heavily kernel memory-management and VFS ABI surface:

- `mm/*`: backing device registration/congestion APIs, percpu allocation, slab/slub allocation, list LRU, GUP, memory mapping/fault helpers, vmalloc, page allocation, swap, DMA pools, sparsemem, hotplug, migration, huge memory, memcg, zsmalloc, CMA, and usercopy checks.
- `fs/*`: open/close helpers, read/write/seek/copy/dedupe paths, file table refcounting, superblock lifecycle/mount helpers, char device registration, stat helpers, and partial exec/binfmt/file-reading symbols.
- Data/type declarations include ABI-sensitive layouts such as `kmem_cache_cpu`, `kmem_cache_node`, `memcg_cache_params`, `page_frag_cache`, `sysinfo`, `swap_info_struct`, `dma_pool`, `mem_section`, `zs_pool`, `size_class`, `file_dedupe_range`, plus enums like `lru_status`, `zs_mapmode`, `vfs_get_super_keying`, and `kernel_read_file_id`.

Dependencies are represented by `type-id-*` cross-references rather than source includes. The visible XML depends on stable interpretation of libabigail’s ABI IR schema: `<abi-instr>`, `<function-decl>`, `<var-decl>`, `<class-decl>`, `<union-decl>`, `<enum-decl>`, `<typedef-decl>`, pointer/qualified/array/function type nodes, and ELF symbol IDs. Many declarations reference kernel headers through `filepath` attributes, but those files are not included here.

Integration role: this file acts as a large fixture for ABI diff tooling. The “new” suffix suggests it is one side of an old/new comparison pair. The XML captures symbol signatures and type layouts precisely enough for `abidiff`/suppression logic to detect or ignore ABI changes in exported kernel interfaces.

Risks and maintenance notes:

- The chunk starts and ends mid-document, so surrounding root metadata, earlier type definitions, and the remainder of `fs/exec.c` are unavailable.
- `type-id` values are local to this XML graph; they should not be treated as semantic names.
- Small layout changes in structs, arrays, enum values, pointer targets, or function signatures can materially affect ABI test expectations.
- Source paths are absolute build paths under `/ws/android/kernel/...`; tests may rely on exact path strings.
- Very large generated XML fixtures are brittle under regeneration because IDs, ordering, and line metadata may shift even when source intent is unchanged.

Study note: read this as ABI evidence, not kernel implementation. The useful questions are “which exported symbols exist?”, “what are their parameter/return type IDs?”, and “which type layouts are part of the recorded comparison surface?”
