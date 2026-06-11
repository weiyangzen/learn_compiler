## `sources/binutils-gdb/gprofng/src/Dbe.h`
Purpose: umbrella C-style API for the gprofng “DBE” layer. It exposes session/view/file/experiment/metric/timeline/control operations to callers without exposing class internals.

Important symbols/configuration: `Obj` is `long long`; almost every API is keyed by `dbevindex` (view index). The surface is broad: experiment lifecycle (`dbeOpenExperimentList`, `dbeDropExperiment`), file/process helpers, metric accessors, selection APIs, filter APIs, timeline APIs, collector-control APIs, and archive/path resolution hooks.

Dependencies: forward-declares `MetricList` and templated `Vector`; includes `stdio.h` and `enums.h`. Many signatures imply dependence on `DbeSession`, `DbeView`, experiments, metric trees, pathmaps, and timeline/query machinery, but those implementations are not visible here.

Integration role: this is the ABI boundary for frontends or command layers that want to drive the profiler engine in a mostly procedural way.

Risks: heavy use of raw `char*`, `Vector<void*>`, and integerly-typed enums/IDs weakens type safety. Ownership/lifetime rules are not expressed in the header. Several APIs are versioned ad hoc (`V2` suffixes), suggesting compatibility accumulation rather than a strongly factored interface.

Study notes: group functions by domain when reading implementations: experiment/session setup, metric registration/query, selection/object lookup, timeline/MP view, collector controls, filesystem/path resolution.

## `sources/binutils-gdb/gprofng/src/DbeApplication.cc`
Purpose: concrete `Application` subclass that installs the global `DbeApplication`, detects IPC mode from argv, and creates the singleton `DbeSession`.

Important symbols/configuration: global `theDbeApplication`; constructor checks `argv[1]` for `-IPC` or `-DIPC`; `initApplication` optionally overrides run dir, installs a progress callback, and returns a 2-element `Vector<char*>` containing status and license/version text.

Dependencies: `Application` base, `DbeSession`, settings inherited from `Application`, string helpers like `dbe_strdup`, i18n macros `GTXT`/`NTXT`.

Integration role: top-level process bootstrap for C++ executables that read experiments.

Risks: licensing logic is effectively stubbed here: `lic_found` is set to `0` and never changed in visible code, so `licpath` currently only affects a mostly dead branch structure. The returned vector uses heap strings with no visible ownership contract.

Study notes: the real behavioral hook is session creation in the constructor; `initApplication` is mostly environment/progress/status plumbing.

## `sources/binutils-gdb/gprofng/src/DbeApplication.h`
Purpose: declaration of the profiler-specific application wrapper.

Important symbols/configuration: `DbeApplication` extends `Application`; public flags `rdtMode` and `ipcMode`; `initApplication` returns startup status data. Global `theDbeApplication` exposes the singleton.

Dependencies: `Application.h`, forward-declared `Vector`.

Integration role: gives executables a typed entry point that guarantees a `DbeSession` exists.

Risks: exposes mutable mode flags publicly; lifetime is singleton-style via external global.

Study notes: minimal header; most behavior is in the `.cc`.

## `sources/binutils-gdb/gprofng/src/DbeArray.h`
Purpose: simple growable array template with manual storage management.

Important symbols/configuration: fields `data`, `count`, `limit`; API is `append`, `get`, `allocate`, `size`, `reset`. Capacity doubles in `resize`.

Dependencies: only template code here, but `memcpy` is used without an explicit include in this header.

Integration role: lightweight internal container for POD-like storage where the project does not use STL containers.

Risks: `allocate()` increments `count` before `resize(count)`, and `resize()` copies `sizeof(ITEM) * count`; if growth happens, that copies past the old initialized range and potentially past the old allocation. Also uses `memcpy` for arbitrary `ITEM`, so non-trivial types are unsafe. No bounds checks beyond `get`, no shrink, no copy/move semantics.

Study notes: treat this as POD-only and scrutinize all call sites for growth behavior; the copy bug is the first thing to verify in downstream usage.

## `sources/binutils-gdb/gprofng/src/DbeCacheMap.h`
Purpose: very fast, lossy direct-mapped cache from key to pointer value.

Important symbols/configuration: inherits `Map<Key_t, ITEM*>`; default size is `1 << 13`; storage is a fixed array of `{key, value}` slots. `get_hash` assumes size is a power of two.

Dependencies: `Map.h`, `memset`, pointer-managed objects owned elsewhere.

Integration role: micro-cache for fast lookups where collisions are acceptable and external code manages object lifetime.

Risks: collisions overwrite existing entries silently by design. `remove(key)` does not verify the stored key matches the requested key, so a hash collision can remove an unrelated entry. Relation-based lookup is stubbed to `NULL`, so it only partially satisfies the `Map` interface.

Study notes: use only where approximate caching is acceptable; not safe as a canonical map.

## `sources/binutils-gdb/gprofng/src/DbeFile.cc`
Purpose: resolves experiment-related file references to real files, archive entries, classpath entries, or pathmapped replacements.

Important symbols/configuration: constructor canonicalizes `name`; state includes `filetype` flags, `location`, `orig_location`, `container`, `jarFile`, `experiment`, `need_refind`, `inArchive`, and cached `stat` data. `get_location()` is the core resolution pipeline. Java handling recognizes `zip:`, `jar:file:`, and `file:` origin syntaxes.

Dependencies: `DbeSession`, `Experiment`, `ExpGroup`, `DbeJarFile`, filesystem helpers (`dbe_stat`, `canonical_path`, `check_access`), path utilities, session search path/pathmap/classpath state.

Integration role: central path resolver shared by load objects, source files, Java classes, archive contents, and remapped binaries/sources.

Risks: extensive raw-string ownership and mutation; `get_location()` mutates internal flags and may extract temporary files. Search order is subtle and behavior changes with `archive_mode`, `filetype`, `orig_location`, and session pathmaps. Temporary extracted jar members are tracked indirectly through `dbeSession->tmp_files`.

Study notes: read `get_location()` in phases: archives/pathmaps, experiment archive lookup, Java-specific lookup, global archive mode, setpath/classpath fallback, then direct filesystem probe.

## `sources/binutils-gdb/gprofng/src/DbeFile.h`
Purpose: declaration of `DbeFile`, the file-resolution/state holder.

Important symbols/configuration: bitmask flags distinguish fiction/load object/source/java/class/jar/directory/file states. Public API includes resolution, stat comparison, archive extraction helpers, and exposed state like `inArchive`, `filetype`, `container`, `orig_location`, `experiment`.

Dependencies: forward declarations for `DbeJarFile`, `Experiment`, `Vector`; relies on `dbe_stat_t` from included project headers via transitive includes.

Integration role: typed wrapper around a logical filename plus all runtime resolution metadata.

Risks: substantial mutable state is public, so invariants rely on convention. Flag combinations are meaningful and easy to misuse.

Study notes: use header plus `get_location()` implementation together; the enum flags define most control flow.

## `sources/binutils-gdb/gprofng/src/DbeJarFile.cc`
Purpose: in-process ZIP/JAR reader used to locate and extract archived Java classes or sources.

Important symbols/configuration: parses end-of-central-directory, supports Zip64 locator/record, stores `ZipEntry` metadata in a sorted `Vector<ZipEntry*>`, and exposes lookup by entry name plus extraction via `copy()`. Compression handling uses zlib `inflateInit2(..., -MAX_WBITS)` for raw deflate streams.

Dependencies: `zlib`, `Data_window` for mapped/random file access, `vec.h` vector helpers, Unix file APIs (`open`, `write`, `unlink`, `close`), project error reporting via `DbeMessages`.

Integration role: backing store for `DbeFile::find_in_jar_file` and Java/classpath archive resolution.

Risks: decompression allocates `xmalloc(ze->size)` in one shot, so malicious or huge archives can cause large memory use. The inflate loop is simplistic and assumes one output buffer sized to final uncompressed size. Only entry-name sorting/search is visible; no path sanitization is needed here because extraction writes to a session-generated temp path, but archive trust still matters.

Study notes: follow three stages: central directory scan (`get_entries`), binary search (`get_entry`), then extraction (`copy`).

## `sources/binutils-gdb/gprofng/src/DbeJarFile.h`
Purpose: declaration of the JAR/ZIP reader wrapper.

Important symbols/configuration: public API is intentionally small: `get_entry()` and `copy()`. Private state is archive name, sorted filename table, and `Data_window`.

Dependencies: `Emsg.h`, forward declarations for `Data_window`, `ZipEntry`, and `Vector`.

Integration role: encapsulates archive parsing so higher layers only deal with lookup and extraction.

Risks: `struct EndCentDir` is referenced in a private method signature but not declared in this header; that relies on permissive declaration patterns from the implementation context and is easy to overlook during refactoring.

Study notes: the header understates complexity; most important behavior is in the parser/extractor implementation.

## `sources/binutils-gdb/gprofng/src/DbeLinkList.h`
Purpose: minimal singly linked list template used as an internal bucket chain/container.

Important symbols/configuration: stores `item` and `next`; `destroy(bool deleteItem)` deletes all successor nodes, optionally deleting their payloads.

Dependencies: none beyond template instantiation.

Integration role: used by `DbeSyncMap` as bucket nodes.

Risks: `destroy()` intentionally does not delete the current head node or its item, only successors; callers must understand that ownership split. Optional `deleteItem` assumes pointer-like `ITEM`.

Study notes: this is a utility for intrusive-ish ownership patterns, not a general-purpose list.

## `sources/binutils-gdb/gprofng/src/DbeLock.cc`
Purpose: thin mutex wrapper implementation.

Important symbols/configuration: constructor initializes `pthread_mutex_t`; `aquireLock()`/`releaseLock()` wrap lock/unlock.

Dependencies: `pthread`, `DbeLock.h`.

Integration role: base class for `DbeSyncMap` to serialize create-once insertion.

Risks: destructor does not call `pthread_mutex_destroy`. Method name is misspelled `aquireLock`, which leaks into callers and API shape.

Study notes: very small wrapper; its only visible consumer here is `DbeSyncMap`.

## `sources/binutils-gdb/gprofng/src/DbeLock.h`
Purpose: declaration of the mutex wrapper.

Important symbols/configuration: encapsulates a single `pthread_mutex_t` with explicit acquire/release methods.

Dependencies: `<pthread.h>`.

Integration role: common synchronization primitive for custom containers instead of RAII locks.

Risks: no RAII guard type, so exception/early-return safety depends on manual discipline. Public API spelling typo is permanent unless callers are updated.

Study notes: simple but non-idiomatic C++ threading wrapper.

## `sources/binutils-gdb/gprofng/src/DbeSession.cc`
Purpose: core session manager for loaded experiments, views, objects, metrics, search paths, dynamic properties, pseudo-objects, and lookup/index infrastructure.

Important symbols/configuration:
- Global singleton `dbeSession`; static `platform` chosen at compile time.
- Constructor deep-initializes settings copy, master vectors/maps, property descriptors, built-in index objects, ELF init, and session defaults.
- `init()` seeds built-in metrics, special load objects/functions/data objects, hash tables, and tab/search-path state.
- Experiment management: `open_experiment`, `setExperimentsGroups`, `drop_experiment`, descendant loading, group handling.
- Object registries: `getDbeFile`, `get_JarFile`, `createLoadObject`, `createSourceFile`, `createFunction`, `createDataObject`, `createIndexObject`.
- Metrics: register/find/drop base metrics and maintain `reg_metrics_tree`.
- Path/search machinery: `set_search_path`, classpath, pathmaps, `set_need_refind`.
- Query/name resolution: `map_Nameto*`, regex match helpers, `ql_parse`, dynamic property registration.

Dependencies: nearly every major gprofng subsystem shown here: experiments, views, expressions, ELF, metrics, memory space, index objects, files/jars, IO/heap activity, parser (`QLParser.tab.hh`), threading (`DbeThreadPool`), settings, utility/i18n helpers.

Integration role: this is the central state hub tying raw experiment ingestion to view-layer queries and UI/CLI-visible behavior.

Risks:
- Very large responsibility surface; lifecycle and invariants are spread across many subsystems.
- Heavy manual ownership with many `new`/`delete`/`destroy` calls and raw `char*`.
- Uses `system("/bin/rm -rf ...")` for temporary/default experiment cleanup; the visible code builds command strings directly from stored paths.
- `open_experiment` parallelizes descendant `read_experiment_data` with a custom thread pool; thread-safety depends on deeper experiment/object code not shown here.
- Name resolution and matching logic is heuristic-heavy, especially for functions and Fortran/C++ forms.

Study notes: read in layers:
1. constructor/`init()` for global state and built-ins,
2. experiment/group lifecycle,
3. object creation registries,
4. metric registration,
5. search path and file resolution interactions,
6. name/query helpers and dynamic index/property machinery.

## `sources/binutils-gdb/gprofng/src/DbeSession.h`
Purpose: declaration of the main session object and its public control/query surface.

Important symbols/configuration: exposes experiment/view management, load object/data object creation, metric registration, path/classpath APIs, matching/query helpers, index-space definition APIs, machine-model hooks, and many publicly accessible state members (`expGroups`, temp files, flags, comparison maps, etc.).

Dependencies: pulls in many core project headers: `vec.h`, `Histable`, `BaseMetric`, `MemorySpace`, `Settings`, `HashMap`, `Experiment`, and multiple forward declarations.

Integration role: primary internal interface used by DBE APIs, views, and object/model classes.

Risks: the public surface is very broad and mixes high-level control with direct field exposure, making invariants hard to enforce. Singleton globals (`dbeSession`) and public containers encourage tight coupling.

Study notes: use the header to map subsystems, then jump into targeted `.cc` methods. The public members reveal which data structures are truly session-global.

## `sources/binutils-gdb/gprofng/src/DbeSyncMap.h`
Purpose: synchronized hash-bucket map for “get or create” object interning.

Important symbols/configuration: inherits `DbeLock`; buckets are `DbeLinkList<ITEM*>**`; `items` keeps a flat list of all values. Hashing uses `crc64(key) % chunkSize`. There are two matching/creation modes: `(name, checksum)` and `(name, runtimePath, DbeFile*)`.

Dependencies: `DbeLock`, `DbeLinkList`, `vec.h`, `crc64`, and ITEM contracts: `compare(...)`, `create_item(...)`, `get_name()`.

Integration role: used for synchronized creation/deduplication of objects such as `LoadObject`.

Risks: classic double-checked locking pattern is implemented manually; correctness depends on ITEM compare/create behavior and the lock wrapper. No lock guard abstraction. Bucket chains are not freed with payload deletion in destructor/reset; it assumes `items` or other owners manage object lifetimes. `CMP_PATH`/`CMP_RUNTIMEPATH`/`CMP_CHKSUM` come from elsewhere and are part of an implicit protocol.

Study notes: this is an interning table, not a general map. The ITEM interface requirements are essential to understand before reuse.

## `sources/binutils-gdb/gprofng/src/DbeThread.cc`
Purpose: custom thread-pool implementation used to run queued DBE work in parallel.

Important symbols/configuration: `DbeThreadPool` sizes itself from `GPROFNG_DBE_NTHREADS` or a caller/default value; `put_queue()` may execute inline when `max_threads == 0`; worker loop blocks on `pthread_cond_wait`, exits when `no_new_queues` is set; `wait_queues()` also drains work on the calling thread.

Dependencies: `pthread`, `DbeThread.h`, utilities/macros for debug logging, project `Vector`.

Integration role: lightweight internal concurrency primitive used by `DbeSession::open_experiment` for parallel descendant experiment data reads.

Risks: cleanup handler is effectively a no-op, so cancellation safety is not meaningful. Condition wait is not guarded by a `while` loop around the predicate; spurious wakeups only cause an extra iteration, so behavior is probably acceptable but informal. Destructor does not destroy mutex/condvar. Queue and counters are manual/shared-state code, so subtle races deserve scrutiny.

Study notes: focus on `put_queue`, `get_queue`, and `wait_queues`; the pool is intentionally simple and join-once.

## `sources/binutils-gdb/gprofng/src/DbeThread.h`
Purpose: declarations for the queue node and thread-pool classes.

Important symbols/configuration: `DbeQueue` is a linked work item with `func`, `arg`, `id`, `next`. `DbeThreadPool` exposes `get_queue`, `put_queue`, `wait_queues`, plus public synchronization primitives and `no_new_queues`.

Dependencies: `pthread`, forward-declared `Vector`, includes `DbeLinkList.h` though this header’s classes do not visibly use it.

Integration role: internal execution framework for small batches of background work.

Risks: exposes mutex/condvar publicly, inviting external coupling. Volatile qualifiers are used on pointers/counters, but volatile is not a threading correctness mechanism by itself.

Study notes: header is small; implementation details in `.cc` matter more for correctness.
