## `sources/mold/third-party/tbb/src/tbbmalloc/backend.cpp`
- Purpose: implements the backend allocator that acquires/releases raw regions, splits and coalesces free blocks, manages region lifetime, and serves slab-aligned or large-object blocks to higher layers.
- Important symbols: `Backend::allocRawMem/freeRawMem`, `GuardedSize`, `FreeBlock`, `MemRegion`, `BackendSync::waitTillBlockReleased`, `CoalRequestQ`, `IndexedBins`, `splitBlock`, `genericGetBlock`, `addNewRegion`, `doCoalesc`, `scanCoalescQ`, `remap`.
- Configuration/macros: `USE_DEFAULT_MEMORY_MAPPING` selects `MapMemory.h`; `CHECK_ALLOCATION_RANGE` enables `UsedAddressRange`; `MALLOC_DEBUG` adds overflow/consistency asserts; `BACKEND_HAS_MREMAP` enables in-place large-object growth; huge-page behavior depends on external `hugePages`.
- Dependencies: relies on `tbbmalloc_internal.h` for core types/macros, `MapMemory/UnmapMemory` for OS pages, `ExtMemoryPool` policy callbacks for user/fixed pools, and backreference helpers when returning large objects.
- Integration role: this is the central shared allocator beneath per-thread slabs and large-object caches. `frontend.cpp` requests slab blocks and large blocks through it; `large_objects.cpp` and cleanup paths drive cache release back into these bins/regions.
- Risks: concurrency is intricate and depends on per-block state transitions in `GuardedSize`; failures in `blockConsumed/blockReleased` pairing or bin removal ordering would corrupt free lists. `doCoalesc` has several rollback paths and delayed-queue fallbacks that are correctness-sensitive under races. Region release is disabled for fixed pools and policy-gated for user pools, so memory retention depends heavily on `ExtMemoryPool` settings.
- Study notes: follow the lifecycle `addNewRegion -> startUseBlock -> splitBlock -> genericPutBlock -> doCoalesc`; understand the distinction between slab-aligned vs large-block bins; note that `sizeTmp` is temporary state while blocks are out of bins or mid-coalescing.

## `sources/mold/third-party/tbb/src/tbbmalloc/backend.h`
- Purpose: declares the backend allocator’s data model, synchronization helpers, bin structures, region metadata, and public backend API used by the rest of tbbmalloc.
- Important symbols: `BackendSync`, `CoalRequestQ`, `MemExtendingSema`, `MemRegionType`, `MemRegionList`, `Backend`, `Backend::Bin`, `Backend::IndexedBins`, `UsedAddressRange`, `MaxRequestComparator`.
- Configuration/constants: binned range is `[8 KiB, 1 MiB]` on small pages and up to `4 MiB` with huge pages; `freeBinsStep` comes from `LargeObjectCache`; `numOfSlabAllocOnMiss = 2`; `HUGE_BIN` is the overflow bin for large retained blocks.
- Dependencies: requires `tbbmalloc_internal.h` first; assumes externally defined types like `Backend`, `FreeBlock`, `LargeMemoryBlock`, `ExtMemoryPool`, `LargeObjectCache`, `BitMaskMin`, `MallocMutex`.
- Integration role: exposes the boundary between frontend/local caches and raw-memory management. The public methods (`getSlabBlock`, `getLargeBlock`, `returnLargeObject`, `setRecommendedMaxSize`, `clean`, `remap`) are the main hooks used elsewhere.
- Risks: many objects are specified as zero-initialized-only (`BackendSync`, `CoalRequestQ`, semaphore-style fields); misuse outside that assumption would break atomics/locks. The header encodes binning and release policy thresholds, so ABI/behavior changes here affect fragmentation and cache interaction globally.
- Study notes: the header is the best map of subsystem responsibilities. Read `sizeToBin`, `toAlignedBin`, and the nested helper classes before diving into `backend.cpp`.

## `sources/mold/third-party/tbb/src/tbbmalloc/backref.cpp`
- Purpose: implements the global backreference table used to validate and locate slab blocks and large-object headers from pointers.
- Important symbols: `BackRefBlock`, `BackRefMain`, `initBackRefMain`, `destroyBackRefMain`, `getBackRef`, `setBackRef`, `BackRefIdx::newBackRef`, `removeBackRef`.
- Structure: `BackRefMain` owns a main array of leaf pointers plus initial embedded leaves; each `BackRefBlock` stores many pointer slots, a bump allocator, free list, allocation count, and linkage for reuse and raw-memory cleanup.
- Dependencies: uses `Backend::getBackRefSpace/putBackRefSpace` for storage, `MallocMutex` plus atomics for synchronization, and types from `tbbmalloc_internal.h` such as `BackRefIdx`, `BlockI`, `FreeObject`, `slabSize`.
- Integration role: `frontend.cpp` stores slab block backrefs and large-object header backrefs; pointer recognition (`isLargeObject`, `isSmallObject`) depends on these mappings. Cleanup code also removes backrefs before returning memory.
- Risks: correctness depends on publication ordering around `lastUsed` and `backRefBl[]`; `getBackRef` performs minimal validation before direct pointer arithmetic into leaf blocks. Free-slot recycling stores next pointers inside the entry storage itself, so corruption here can misclassify arbitrary pointers as allocator-owned.
- Study notes: distinguish two levels of allocation pressure: leaf-slot allocation within a `BackRefBlock` and leaf-block growth via `requestNewSpace()`. The “active block + reusable list” policy is optimized for frequent small metadata allocations.

## `sources/mold/third-party/tbb/src/tbbmalloc/def/lin32-tbbmalloc.def`
- Purpose: ELF version-script style export control for 32-bit Linux builds of `tbbmalloc`.
- Exported API: scalable allocation entry points (`scalable_malloc/free/realloc/calloc`, aligned APIs, `scalable_msize`, allocation mode/command) plus “safer” wrappers and pool APIs with 32-bit-mangled C++ names.
- Hidden/local symbols: wildcard-hides most internal `rml`, `tbb`, `__TBB`, ITT, and Intel compiler runtime symbols.
- Integration role: defines the shared-library ABI surface seen by dynamic linkers and consumers; protects internal allocator implementation from accidental symbol export.
- Risks: mangled pool symbol names are architecture/compiler-ABI sensitive; changes to signatures or namespace mangling require synchronized updates here. Missing exports would break runtime linking even if code compiles.

## `sources/mold/third-party/tbb/src/tbbmalloc/def/lin64-tbbmalloc.def`
- Purpose: Linux 64-bit export map for `tbbmalloc`.
- Exported API: same allocator/public pool surface as the 32-bit map, but with 64-bit Itanium C++ mangled names (`size_t`/`intptr_t` width changes are reflected in the symbol spellings).
- Hidden/local symbols: masks internal TBB/RML/ITT and Intel runtime symbols from the dynamic symbol table.
- Integration role: this is the ABI contract for 64-bit Linux shared builds; the allocator’s public C and C++ entry points must stay aligned with these names.
- Risks: pool function name differences versus `lin32` are intentional ABI differences, not duplicates. Any signature drift in public pool APIs will silently desynchronize the def file from object code until link/package time.

## `sources/mold/third-party/tbb/src/tbbmalloc/def/mac64-tbbmalloc.def`
- Purpose: exported symbol list for macOS 64-bit builds.
- Exported API: underscore-prefixed Mach-O symbols for scalable allocation APIs, safer wrappers, `__TBB_malloc_free_definite_size`, and pool APIs with Itanium-style mangling.
- Notable difference: unlike Linux version scripts, this is a plain allowlist rather than global/local pattern filtering.
- Integration role: constrains the Mach-O exported namespace for the allocator dynamic library.
- Risks: every public symbol must be explicitly listed; omissions directly remove API surface. macOS name decoration differs from ELF/PE, so symbols cannot be copied mechanically from other def files.

## `sources/mold/third-party/tbb/src/tbbmalloc/def/win32-tbbmalloc.def`
- Purpose: PE export definition file for 32-bit Windows builds.
- Exported API: C allocator entry points plus decorated MSVC C++ pool API names (`?pool_create@rml@@...` etc.).
- Integration role: fixes exported names for DLL consumers and bridges MSVC decoration differences relative to ELF/Mach-O builds.
- Risks: decorated names are compiler-ABI specific; any calling convention or parameter-width change breaks compatibility. This file exports no internal helpers, so fallback/safer behavior must remain reachable through the listed entry points only.

## `sources/mold/third-party/tbb/src/tbbmalloc/def/win64-tbbmalloc.def`
- Purpose: PE export definition file for 64-bit Windows builds.
- Exported API: same public allocator surface as `win32`, with 64-bit MSVC-mangled pool symbols (`_J`, `_K`, pointer-width differences).
- Integration role: authoritative DLL export list for x64 Windows consumers.
- Risks: symbol spellings differ materially from `win32`; mixing them would fail linkage. Public ABI stability for pool functions depends on keeping these decorated names synchronized with source signatures.

## `sources/mold/third-party/tbb/src/tbbmalloc/frontend.cpp`
- Purpose: implements the public malloc/free/realloc/aligned/pool APIs, thread-local small-object allocation, bootstrap/startup allocation, thread shutdown handling, initialization, and object recognition/validation.
- Important symbols: `MemoryPool`, `TLSData`, `Block`, `Bin`, `FreeBlockPool`, `LocalLOC`, `BootStrapBlocks`, `ThreadId`, `internalPoolMalloc/free`, `allocateAligned`, `reallocAligned`, `isLargeObject`, `isSmallObject`, `doInitialization`, exported `scalable_*` and `pool_*` functions.
- Configuration/macros: platform split via `USE_PTHREAD`/`USE_WINTHREAD`; recursion support via `MALLOC_CHECK_RECURSION`; optional `USE_INTERNAL_TID`; `FREELIST_NONBLOCKING` enables atomic public free lists; `MALLOC_ZONE_OVERLOAD_ENABLED`, `COLLECT_STATISTICS`, `MALLOC_TRACE`, `__TBB_SOURCE_DIRECTLY_INCLUDED` all change behavior.
- Dependencies: heavily depends on `tbbmalloc_internal.h`, backend APIs, backreference APIs, large-object cache, TBB environment/ITT helpers, TLS APIs, and platform threading primitives.
- Integration role: this is the allocator’s main entry layer. Small allocations stay mostly thread-local in `Block`/`Bin`; large allocations route through `LargeObjectCache` and backend; user-created pools reuse the same machinery with different raw alloc/free policies.
- Risks: many hot paths rely on subtle ownership invariants (`tlsPtr`, `ownerTid`, `nextPrivatizable`, `publicFreeList`). Pointer recognition for safer APIs intentionally probes memory and uses SEH/guards to tolerate foreign pointers, which is security- and correctness-sensitive. Shutdown paths coordinate TLS destructors, pool lists, and library unload races; those are historically fragile areas.
- Study notes: read in layers: initialization and pool creation, then small-object path (`internalPoolMalloc` + `Block`/`Bin`), then large/aligned path (`getFromLLOCache`, `allocateAligned`), then shutdown/safer APIs. `Block` header layout and bin sizing constants are key to understanding slab behavior.

## `sources/mold/third-party/tbb/src/tbbmalloc/large_objects.cpp`
- Purpose: implements the large-object cache (LOC), including per-size-bin caching, aging/cleanup heuristics, aggregator-based serialized bin operations, and backend interaction for large allocations.
- Important symbols: `LargeObjectCache`, `LargeObjectCacheImpl<Props>`, nested `CacheBin`, `CacheBinFunctor`, `CacheBinOperation`, `OpGet/PutList/Clean*`, `ExtMemoryPool::mallocLargeObject/freeLargeObject/hardCachesCleanup/softCachesCleanup/remap`.
- Configuration/behavior: cache range is split into “large” and “huge” classes via template props; `hugeSizeThreshold` is configurable via env var `TBB_MALLOC_SET_HUGE_SIZE_THRESHOLD` or API; cleanup frequency is time-based using a monotonically increasing cache time.
- Dependencies: uses `tbbmalloc_internal.h`, TBB environment accessors, backend large-block allocation/return, `BackRefIdx` creation/removal, `MallocAggregatedOperation` infrastructure, and pool-wide cache-cleanup flags.
- Integration role: sits between frontend large-object requests and backend raw-region allocation. It caches `LargeMemoryBlock`s for reuse, coordinates periodic cleanup, and updates backend/cache accounting during allocation, free, and remap.
- Risks: the aggregator preprocessing/merge logic is nontrivial and correctness-critical; it coalesces multiple GET/PUT/CLEAN/USED_SIZE operations into one serialized pass. Aging logic (`ageThreshold`, `lastCleanedAge`, `lastGet`) affects memory retention and may be hard to reason about under time overflow, though debug checks acknowledge wraparound. Cleanup ordering matters: local caches and orphaned blocks are drained before LOC/backend cleanup.
- Study notes: understand three levels: per-thread `LocalLOC` in `frontend.cpp`, global LOC bins here, and backend regions in `backend.cpp`. The cache stores exact-size bins, not best-fit ranges, and first release of some sizes may bypass caching to seed aging heuristics.
