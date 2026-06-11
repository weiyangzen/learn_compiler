## `sources/pkg-config/glib/glib/deprecated/gcompletion.c`
- Purpose: deprecated string-completion engine over a `GList` of items or arbitrary records mapped to strings via `GCompletionFunc`.
- Important symbols: `GCompletion` state (`items`, `cache`, `prefix`, `func`, `strncmp_func`); `g_completion_complete()` performs prefix filtering and cache reuse; `g_completion_complete_utf8()` trims `new_prefix` to a valid UTF-8 boundary; `completion_check_cache()` computes the longest common suffix extension among cached matches.
- Dependencies: GLib list/memory/utilities (`g_list_*`, `g_strdup`, `g_new0`, `g_return_*`), Unicode helpers (`g_utf8_find_prev_char`, `g_utf8_get_char_validated`), libc `strncmp/strlen/strncpy`.
- Integration role: implementation behind deprecated public API in `gcompletion.h`; keeps ABI alive while suppressing internal deprecation warnings with `GLIB_DISABLE_DEPRECATION_WARNINGS`.
- Risks: cache invalidation is manual and coarse; matching is byte-oriented unless caller swaps `strncmp_func`; `g_completion_set_compare()` lacks a null check on `cmp`; returned match list is internal mutable state, not owned by caller.
- Study notes: cache optimization only narrows prior results when the new prefix extends the cached prefix; empty `prefix` bypasses filtering and returns all items directly; test harness under `#ifdef TEST_COMPLETION` shows intended usage.

## `sources/pkg-config/glib/glib/deprecated/gcompletion.h`
- Purpose: deprecated public declarations for `GCompletion`.
- Important symbols: exposed struct layout of `_GCompletion`; function-pointer types `GCompletionFunc` and `GCompletionStrncmpFunc`; all entry points marked `GLIB_DEPRECATED_IN_2_26`.
- Dependencies: inclusion gate requires `<glib.h>` or `GLIB_COMPILATION`; depends on `glib/glist.h` for `GList`.
- Integration role: ABI/header contract for the implementation in `gcompletion.c`; struct exposure means layout is part of compatibility surface.
- Risks: public struct fields allow external code to couple to internals such as cache/prefix; deprecation means callers should expect minimal maintenance.
- Study notes: `strncmp_func` compares byte prefixes, so UTF-8-safe completion relies on calling `g_completion_complete_utf8()` after ordinary filtering.

## `sources/pkg-config/glib/glib/deprecated/gmain.h`
- Purpose: compatibility header mapping obsolete main-loop names to current `g_main_loop_*` / `g_main_context_*` APIs.
- Important symbols: macro aliases such as `g_main_new`, `g_main_run`, `g_main_iteration`, `g_main_pending`, `g_main_set_poll_func`.
- Dependencies: wraps `<glib/gmain.h>` and relies entirely on modern GLib main-loop types/functions.
- Integration role: source-compatibility shim only; no new runtime implementation.
- Risks: macro aliases can hide type/signature mismatches and complicate debugging; typoed deprecation docs (`Deprected`) show low-maintenance status.
- Study notes: every alias targets the default main context (`NULL`) where relevant, preserving old semantics.

## `sources/pkg-config/glib/glib/deprecated/grel.c`
- Purpose: deprecated relation/tuple container implementing a tiny indexed table abstraction, documented as effectively limited to 2 fields.
- Important symbols: opaque `GRelation` with `all_tuples`, per-field `hashed_tuple_tables`, `count`; `GTuples` result storage via internal `GRealTuples`; tuple hashing/equality helpers only implement 2-field tuples (`tuple_hash_2`, `tuple_equal_2`); CRUD-like API via `g_relation_insert/select/delete/count/exists`.
- Dependencies: GLib hash tables, slices, strings, logging/assertions (`g_hash_table_*`, `g_slice_*`, `GString`, `g_log`, `g_assert`), variadic argument handling.
- Integration role: keeps historical database-like API alive; indexes are optional per field and must be created before inserts.
- Risks: implementation hard-fails for field counts other than 2 via `g_error`; comparisons are raw pointer identity, not deep equality; delete path leaves empty per-key hash tables (`FIXME`); selection copies tuple pointers into a flat buffer rather than returning live tuple objects.
- Study notes: `all_tuples` stores tuple pointers as both key and value; indexed lookups use a two-level hash table (`field value -> set of tuples`); destroy/free functions never free pointed-to payloads, only tuple containers.

## `sources/pkg-config/glib/glib/deprecated/grel.h`
- Purpose: deprecated public API for relations/tuples.
- Important symbols: opaque `GRelation`, semi-public `GTuples` exposing only `len`, variadic insertion/existence checks, tuple access through `g_tuples_index()`.
- Dependencies: inclusion gate plus `glib/gtypes.h` for core GLib types and hash/equality callback types.
- Integration role: public ABI/header for `grel.c`; comments explain intended relational model and indexing rules.
- Risks: variadic interfaces are type-unsafe; public `GTuples.len` is the only stable visible field, so callers must not assume backing layout.
- Study notes: header comments already acknowledge simple-table semantics and required pre-indexing before inserts.

## `sources/pkg-config/glib/glib/deprecated/gthread-deprecated.c`
- Purpose: implementation of deprecated thread primitives and compatibility wrappers kept after GLib’s modern thread API became automatic/static-initializable.
- Important symbols: exported compatibility globals `g_thread_use_default_impl`, `g_thread_functions_for_glib_use`, `g_thread_gettime`, `g_threads_got_initialized`; deprecated constructors/wrappers like `g_thread_create[_full]`, `g_static_mutex_*`, `g_static_rec_mutex_*`, `g_static_rw_lock_*`, `g_private_new`, `g_static_private_*`, `g_mutex_new/free`, `g_cond_new/free`, `g_cond_timed_wait`.
- Dependencies: modern GLib threading primitives (`GMutex`, `GCond`, `GRecMutex`, `GPrivate`), `GArray`/`GSList`, slices, atomic ops, monotonic/real time helpers, internal thread helpers from `gthreadprivate.h`.
- Integration role: bridges old ABI and semantics onto current implementations; several deprecated structs lazily allocate modern lock objects and keep legacy behavior/macros working.
- Risks: many APIs are no-ops or partially emulated (`g_thread_set_priority`, ignored `bound/priority`, `g_thread_supported()` always true); `GStaticPrivate` reuses numeric indices and depends on deferred cleanup of stale per-thread slots; lock wrappers assume callers obey old lifecycle rules and can still hit undefined behavior if freed while locked/in use.
- Study notes: `g_thread_foreach()` snapshots then rechecks thread membership to avoid iterating dead threads; `g_static_rw_lock` is implemented explicitly with counters/conds and writer preference; timed wait converts legacy `GTimeVal` to monotonic deadlines.

## `sources/pkg-config/glib/glib/deprecated/gthread.h`
- Purpose: deprecated thread header exposing legacy enums, structs, macros, globals, and function declarations.
- Important symbols: `GThreadPriority`, legacy `_GThread` layout, `GThreadFunctions` vtable, `GStaticMutex`, `GStaticRecMutex`, `GStaticRWLock`, `GStaticPrivate`, `g_thread_supported()` hardcoded to `1`, many `GLIB_DEPRECATED_IN_2_32[_FOR]` declarations.
- Dependencies: wraps modern `<glib/gthread.h>`; conditionally includes `<pthread.h>` for ABI-compatible field shapes on non-Windows.
- Integration role: preserves source and binary compatibility for pre-2.32 thread code; macros like `g_static_mutex_lock()` delegate directly to modern mutex calls.
- Risks: exposed legacy struct layouts are ABI constraints; some deprecation replacement annotations look slightly inconsistent (`g_static_rec_mutex_try_lock` vs declared `trylock`, `g_rec_mutex_free` naming); `g_thread_supported()` being constant may mask old initialization assumptions.
- Study notes: header deliberately keeps platform-specific padding/unused fields to preserve binary layout, not semantics.

## `sources/pkg-config/glib/glib/docs.c`
- Purpose: documentation-only compilation unit collecting gtk-doc comments for macros, typedefs, constants, and portability notes that do not belong to executable source files.
- Important symbols/configuration: section blocks for `types`, `type_conversion`, `byte_order`, `numerical`, `macros`, `macros_misc`, `windows`; documents ABI-relevant macro contracts such as `G_GINT64_FORMAT`, `G_STATIC_ASSERT`, `GLIB_DISABLE_DEPRECATION_WARNINGS`, pointer/int conversion macros, endian conversion macros.
- Dependencies: no code-level dependencies beyond being compiled as a source file containing comments.
- Integration role: feeds generated API documentation; centralizes semantics for public macros that are defined elsewhere.
- Risks: because it is comments only, it can drift from actual implementation/macros if not maintained in lockstep.
- Study notes: useful for understanding intended portability guarantees and format/endianness contracts when reading surrounding headers.

## `sources/pkg-config/glib/glib/galloca.h`
- Purpose: portability wrapper for stack allocation, exposing `g_alloca()` and typed helper `g_newa()`.
- Important symbols/configuration: platform/compiler selection for `alloca` via `__builtin_alloca`, `<alloca.h>`, `_alloca`, AIX pragma, or fallback declaration; inclusion guard enforces `<glib.h>` inclusion pattern.
- Dependencies: `glib/gtypes.h`; platform macros like `__GNUC__`, `GLIB_HAVE_ALLOCA_H`, `_MSC_VER`, `__BIONIC__`, `_AIX`.
- Integration role: shared low-level header used by code needing fast stack allocation without hardcoding platform/compiler specifics.
- Risks: stack allocation failure is unchecked and can crash; lifetime is scope/frame-bound; macro docs explicitly warn about interaction with GCC variable-length arrays.
- Study notes: `g_newa(type, n)` is only a casted size multiplication over `g_alloca`; ABI relevance is in compile-time portability behavior, not runtime symbol export.

## `sources/pkg-config/glib/glib/garray.c`
- Purpose: implementation of three resizable container families: `GArray` (typed byte buffer), `GPtrArray` (pointer vector), and `GByteArray` (byte-specialized `GArray`).
- Important symbols: internal `GRealArray` and `GRealPtrArray` add allocation size, element size, refcount, and destroy hooks beyond public headers; growth handled by `g_array_maybe_expand()` / `g_ptr_array_maybe_expand()` using `g_nearest_pow()` and `MIN_ARRAY_SIZE`; free paths centralized in `array_free()` / `ptr_array_free()`.
- Dependencies: memory/thread helpers (`g_slice_*`, `g_realloc`, atomic refcount ops), sorting via `g_qsort_with_data`, `GBytes` conversion, `g_mem_gc_friendly`, `g_memmove`, assertions/macros from other GLib headers.
- Integration role: core mutable sequence implementation reused directly by public array APIs and indirectly by other GLib subsystems; `GByteArray` is thin wrapper over `GArray`.
- Risks: removal APIs with destroy hooks can return pointers that the free function may already have destroyed (`g_ptr_array_remove_index*`); wrapper-preserving `free` behavior when refcount > 1 is subtle; expansion uses power-of-two bytes and could overflow silently only insofar as `guint` arithmetic permits; raw `memcpy/memmove` assume trivially movable elements unless caller provides cleanup only.
- Study notes: `zero_terminated` adds an extra zeroed element slot, not a semantic length change; `clear_func` on `GArray` clears element contents but must not free the element storage itself; stable sort guarantee is implemented by avoiding libc `qsort`.

## `sources/pkg-config/glib/glib/garray.h`
- Purpose: public declarations and lightweight macros for dynamic arrays, pointer arrays, and byte arrays.
- Important symbols: public struct prefixes (`data`/`len`, `pdata`/`len`), convenience macros `g_array_append_val`, `g_array_insert_val`, `g_array_index`, `g_ptr_array_index`; API declarations with availability markers.
- Dependencies: `glib/gtypes.h`; forward declaration of `GBytes`.
- Integration role: stable public header matching the implementations in `garray.c`; intentionally exposes only leading public fields while hiding allocator/refcount internals.
- Risks: macro helpers take addresses of arguments, so literals/rvalues are unsafe as documented; public structs are prefix views onto larger private structs, so binary consumers must not allocate/copy them manually.
- Study notes: header shows ownership surface clearly: array free functions may return underlying segment, while ref/unref enable shared ownership.

## `sources/pkg-config/glib/glib/gasyncqueue.c`
- Purpose: thread-safe asynchronous queue built on `GQueue`, with internal locking/condition variable and atomic refcounting.
- Important symbols: `_GAsyncQueue` fields (`GMutex`, `GCond`, `GQueue`, `item_free_func`, `waiting_threads`, `ref_count`); blocking pop core in `g_async_queue_pop_intern_unlocked()`; sorted insertion/sort using `SortData` and inverted compare wrapper; deprecated compatibility APIs `g_async_queue_ref_unlocked`, `g_async_queue_unref_and_unlock`, `g_async_queue_timed_pop[_unlocked]`.
- Dependencies: modern GLib threading primitives, `GQueue`, monotonic/real time helpers, deprecated `GTimeVal` via `deprecated/gthread.h`.
- Integration role: foundational producer/consumer primitive for multithreaded GLib code; private helper `_g_async_queue_get_mutex()` exposes its lock to internal users.
- Risks: queue forbids pushing `NULL`, so `NULL` is reserved as “no item/timeout”; `length` semantics are non-intuitive because it subtracts waiting threads; destruction asserts `waiting_threads == 0`, so callers must not drop the last reference while consumers are blocked.
- Study notes: enqueue uses `push_head` and dequeue uses `pop_tail`, preserving FIFO order; timeout APIs use monotonic deadlines for robustness against wall-clock changes.

## `sources/pkg-config/glib/glib/gasyncqueue.h`
- Purpose: public API for `GAsyncQueue`.
- Important symbols: opaque `GAsyncQueue`, lock/unlock APIs, ref/unref, push/pop/timeout/sort operations, deprecated unlocked-ref and `GTimeVal`-based timed pop variants.
- Dependencies: `glib/gthread.h` for `GMutex`, `GDestroyNotify`, `GCompareDataFunc`, `GTimeVal`.
- Integration role: public contract for the implementation in `gasyncqueue.c`; exposes both normal and `_unlocked` variants for batching operations under manual lock.
- Risks: API split between locked and unlocked variants requires strict caller discipline to avoid deadlocks; deprecated timed-pop APIs preserve legacy time representation.
- Study notes: `g_async_queue_new_full()` is the only constructor carrying item cleanup semantics.

## `sources/pkg-config/glib/glib/gasyncqueueprivate.h`
- Purpose: internal-only helper declaration for accessing a queue’s mutex.
- Important symbols: `_g_async_queue_get_mutex(GAsyncQueue *)`.
- Dependencies: includes public `gasyncqueue.h`.
- Integration role: gives other GLib internals a way to integrate queue locking with external wait/coordination code without exposing this in the public API.
- Risks: private header couples internal code to `GAsyncQueue` internals; changing mutex storage would require coordinated internal updates.
- Study notes: minimal surface strongly suggests mutex access is intentionally hidden from public consumers.
