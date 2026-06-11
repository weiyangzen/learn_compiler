## `sources/mold/third-party/mimalloc/src/libc.c`
Purpose: minimal libc replacement layer used very early in process lifetime, both to reduce libc linkage and to avoid allocator-recursion/CRT-init problems before `main` when mimalloc may already intercept allocation.

- Core string helpers are `_mi_toupper`, `_mi_strnicmp`, `_mi_strlcpy`, `_mi_strlcat`, `_mi_strlen`, `_mi_strnlen`; they are deliberately tiny and null-tolerant.
- `_mi_getenv` is a guarded wrapper around `_mi_prim_getenv`; with `MI_NO_GETENV` it hard-disables env lookup, otherwise it rejects tiny buffers (`result_size < 64`).
- The formatting layer is `_mi_vsnprintf`/`_mi_snprintf`, backed by `mi_outc`, `mi_outs`, `mi_out_fill`, `mi_out_alignright`, and `mi_out_num`.
- Supported format surface is intentionally narrow: signed/unsigned integers, hex/pointers, strings, width/fill/alignment, and limited length modifiers (`z`, `t`, `l`, `ll`, `L`). This is enough for allocator diagnostics without pulling in full libc `printf`.
- Integration role: `options.c`, `prim/unix/prim.c`, and message/error paths rely on these helpers for env parsing and logging without early-runtime hazards.
- Dependencies are only mimalloc headers plus `_mi_prim_getenv`; no direct libc formatting/environment APIs are used in the active path.
- Risk: `_mi_strnicmp` compares uppercased bytes during the loop but returns raw `*s - *t` on exit, so ordering is not fully case-insensitive; likely acceptable because callers use it as equality/prefix testing.
- Risk: `_mi_vsnprintf` silently drops non-printable characters and handles `INTMAX_MIN` conservatively (`x > INTMAX_MIN` before negation), so it is diagnostic-safe but not a general `snprintf` replacement.
- Study note: pointer formatting width logic is allocator-specific and attempts stable fixed-width hex output without libc.

## `sources/mold/third-party/mimalloc/src/options.c`
Purpose: central runtime option table, early logging pipeline, and error/reporting infrastructure for mimalloc.

- `options[]` is the authoritative option descriptor table: default value, init state, enum index, current name, and optional legacy env name. Defaults are heavily compile-time configurable via `MI_DEFAULT_*`.
- `mi_option_init` lazily initializes each option from environment variables prefixed with `mimalloc_`, supports legacy names, boolean text values, and numeric size suffixes (`K/M/G/T`, normalized to KiB for some options).
- `_mi_options_init` eagerly initializes all options at process load, sets message limits, resolves guarded-mode incompatibility with large OS pages, and optionally prints config when verbose.
- Access API is split between `_mi_option_get_fast` and public helpers like `mi_option_get`, `mi_option_get_clamp`, `mi_option_get_size`, `mi_option_set`, and enable/disable wrappers.
- Output handling is staged: before user registration, messages accumulate in `out_buf`; after process load, `mi_add_stderr_output` mirrors to stderr; `mi_register_output` replaces the sink and flushes buffered output.
- Reentrancy protection for logging is via thread-local `recurse` plus `_mi_preloading()` checks on Apple/TLS-guarded builds; this is critical because allocator diagnostics can happen while malloc redirection is active.
- Error/warning emission is rate-limited with atomic `error_count`/`warning_count`, and `_mi_error_message` additionally invokes a registered error handler or default abort policy depending on `MI_DEBUG`, `MI_SECURE`, and `MI_XMALLOC`.
- Dependencies include the local libc shims (`_mi_str*`, `_mi_vsnprintf`), atomic helpers, primitive stderr/env hooks, thread-id helpers, and compile-time feature macros.
- Risk: option descriptors are intentionally racy during first initialization across threads; comments say this is acceptable because the same value should converge, but it is still non-serialized state mutation.
- Risk: invalid env parsing uses `strstr("1;TRUE;YES;ON", buf)`-style membership checks, which assumes exact uppercase tokens produced by prior normalization; it is simple but not a token parser.
- Study note: this file is the best entry point for understanding runtime tunables, diagnostics, and early-boot constraints.

## `sources/mold/third-party/mimalloc/src/os.c`
Purpose: OS-facing memory policy layer above platform primitives, responsible for page sizing, alignment strategy, commit/decommit/reset/protect behavior, huge-page reservation, and NUMA discovery.

- `mi_os_mem_config` caches OS capabilities such as page size, large page size, overcommit, partial-free support, and virtual-reserve support; `_mi_os_init` fills it via `_mi_prim_mem_init`.
- Allocation policy helpers include `_mi_os_good_alloc_size`, `_mi_os_use_large_page`, and `_mi_os_get_aligned_hint`; the hint path reserves a high-address range for aligned mappings on capable 64-bit systems.
- Primitive allocation/free wrappers are `mi_os_prim_alloc_at`, `mi_os_prim_alloc`, `mi_os_prim_alloc_aligned`, and `mi_os_prim_free`; they update global stats and isolate platform error handling.
- Public allocator-facing entry points are `_mi_os_alloc`, `_mi_os_alloc_aligned`, `_mi_os_alloc_aligned_at_offset`, `_mi_os_free`, and `_mi_os_free_ex`, using `mi_memid_t` to preserve base pointer and commitment details.
- Page-state operations are `_mi_os_commit`, `_mi_os_commit_ex`, `_mi_os_decommit`, `_mi_os_reset`, `_mi_os_purge_ex`, `_mi_os_protect`, and `_mi_os_unprotect`; they all page-align ranges before delegating to `_mi_prim_*`.
- Huge-page support is specialized: `_mi_os_alloc_huge_os_pages` reserves contiguous 1 GiB pages one-at-a-time with timeout/partial-success handling, while `mi_os_free_huge_os_pages` frees per-page.
- NUMA helpers cache `_mi_numa_node_count`, honor `mi_option_use_numa_nodes`, and fall back to primitive OS detection.
- Integration role: this is the allocator’s portability boundary between generic page/segment logic and OS-specific `prim/*` backends.
- Dependencies are pervasive: option system, stats, random/default heap for hint randomization, timing, primitive allocation APIs, and memid encoding.
- Risk: `_mi_os_free_ex` has a suspicious branch `if (csize==0) { _mi_os_good_alloc_size(size); }` that computes and discards the rounded size; if not set elsewhere, zero-sized `memid.mem.os.size` metadata could lead to incorrect free accounting or behavior.
- Risk: partial decommit/commit semantics vary by platform, so `still_committed` and `memid.mem.os.base` must stay consistent with lower layers; alignment fallback paths are particularly delicate on Windows.
- Study note: read this together with a platform `prim.c` to understand what “commit”, “reset”, and “huge pages” mean per OS.

## `sources/mold/third-party/mimalloc/src/page-queue.c`
Purpose: intrusive queue management for per-size-class page lists, included directly into `page.c` to support page selection and movement between normal/full/huge queues.

- The file is gated by `MI_IN_PAGE_C`; it is not compiled standalone and assumes `page.c` context plus internal page/heap types.
- `mi_bin(size)` is the key size-class mapping function. It converts byte size to word size, respects minimum alignment macros (`MI_ALIGN2W`/`MI_ALIGN4W`), and uses top-bit bucketing for medium objects.
- Queue identity helpers distinguish huge/full/special queues by sentinel `block_size` values rather than separate types.
- `mi_heap_queue_first_update` maintains `heap->pages_free_direct`, a direct lookup array for small sizes; this is an important fast path and requires updating size ranges when queue heads change.
- Core list operations are `mi_page_queue_remove`, `mi_page_queue_push`, `mi_page_queue_move_to_front`, and the `enqueue_from*` variants for moving pages between queues without changing ownership.
- `_mi_page_queue_append` is used during heap absorption: it rewrites each page’s heap pointer atomically and forces delayed-free mode coordination before splicing the list.
- Debug-only validators (`mi_page_queue_contains`, `mi_heap_contains_queue`) enforce list integrity and queue membership assumptions.
- Integration role: `page.c` uses these helpers to keep per-heap page queues ordered for allocation reuse, retirement, and full-page isolation.
- Dependencies include page metadata helpers (`mi_page_block_size`, `mi_page_is_huge`, delayed-free APIs), heap queue arrays, and atomic heap pointer storage.
- Risk: correctness relies on encoded queue invariants such as special sentinel `block_size` values and queue membership matching `mi_page_is_in_full`; subtle corruption here will misroute pages across bins.
- Study note: `mi_bin` and `mi_heap_queue_first_update` explain much of mimalloc’s small-allocation fast path behavior.

## `sources/mold/third-party/mimalloc/src/page.c`
Purpose: allocator core for page lifecycle and generic allocation fallback, built around page initialization, free-list extension, queue management, delayed frees, and large/huge allocation routing.

- It textually includes `page-queue.c`, so queue logic and page logic form one compilation unit.
- Validation/debug helpers (`mi_page_list_count`, `mi_page_list_is_valid`, `_mi_page_is_valid`) assert page metadata, block-list structure, queue membership, and zeroed-free invariants.
- Delayed-free coordination is centered on `_mi_page_use_delayed_free`, `_mi_page_try_use_delayed_free`, `_mi_page_thread_free_collect`, and `_mi_page_free_collect`; this merges remote-thread frees back into page-local lists safely.
- Page lifecycle operations include `_mi_page_reclaim`, `mi_page_fresh_alloc`, `mi_page_fresh`, `_mi_page_unfull`, `_mi_page_abandon`, `_mi_page_force_abandon`, `_mi_page_free`, `_mi_page_retire`, and `_mi_heap_collect_retired`.
- Free-list provisioning is incremental: `mi_page_extend_free` grows capacity in bounded chunks, using sequential linking or randomized slice interleaving (`mi_page_free_list_extend_secure`) depending on `MI_SECURE`.
- `mi_find_free_page` and `mi_page_queue_find_free_ex` implement page selection. They collect frees, move exhausted pages to the full queue, prefer fuller reusable pages, and allocate fresh pages as fallback.
- Large and huge allocations bypass normal bins through `mi_large_huge_page_alloc`; `mi_find_page` chooses between normal bins and huge-page/huge-segment allocation based on size and requested alignment.
- `_mi_malloc_generic` is the generic slow path behind fast allocation macros: it performs periodic maintenance, deferred-free callbacks, heap collection, page acquisition, and final block allocation/zeroing.
- Integration role: this is the bridge between segment management, heap-local queues, and the external allocation API. Most allocator behavior emerges from this file.
- Dependencies include segment APIs (`_mi_segment_page_alloc/free/abandon`), page/block encoding helpers, option querying, stats, OS-good-size rounding, and the deferred-free callback registration API.
- Risk: concurrency around delayed frees is subtle. `xthread_free`, `thread_delayed_free`, and delayed flags must remain consistent or pages can appear full/empty incorrectly or retain cross-thread references during abandonment.
- Risk: retirement heuristics (`MI_RETIRE_CYCLES`) deliberately trade RSS against reuse latency; changing them can shift benchmark behavior materially.
- Study note: follow `_mi_malloc_generic` plus `mi_find_free_page` for the main allocation story; follow `_mi_page_free_collect` plus `_mi_page_unfull` for cross-thread free recovery.

## `sources/mold/third-party/mimalloc/src/prim/emscripten/prim.c`
Purpose: Emscripten/WebAssembly primitive backend, layering mimalloc on top of `emmalloc` instead of raw `sbrk`/mmap semantics.

- `_mi_prim_mem_init` hardcodes WebAssembly realities: 64 KiB pages, 16-byte allocation granularity, no overcommit, no partial free, no virtual reserve.
- `_mi_prim_alloc` delegates to `emmalloc_memalign`, normalizing alignment to at least 8 bytes; `_mi_prim_free` delegates to `emmalloc_free`.
- Commit/decommit/reset/protect are effectively no-ops, reflecting the lack of meaningful VM controls in this target.
- Huge pages and NUMA are unsupported: `_mi_prim_alloc_huge_os_pages` returns `ENOSYS`, node queries return a single node.
- Output goes to `emscripten_console_error`; env lookup is disabled for code-size reasons; clock uses `emscripten_date_now`.
- Randomness comes from `getentropy`, unlike WASI where it is entirely disabled in this subset.
- Optional pthread integration uses a TLS key to trigger `_mi_thread_done` on thread exit.
- Integration role: supplies the primitive interface expected by `os.c` and higher layers while acknowledging that many VM features simply do not exist in Emscripten.
- Risk: `_mi_prim_commit` always reports `*is_zero = false`, so higher layers cannot rely on zero-fill knowledge for this platform.
- Study note: this backend is intentionally minimal and feature-poor; compare with `prim/wasi/prim.c` for another wasm target with a different growth strategy.

## `sources/mold/third-party/mimalloc/src/prim/osx/alloc-override-zone.c`
Purpose: macOS allocator override via the malloc zone API, optionally reinforced by DYLD interposition to route Apple-specific allocation entry points into mimalloc.

- This file is only active with `MI_MALLOC_OVERRIDE` on Apple platforms.
- `mi_malloc_zone` and `mi_introspect` define a custom `malloc_zone_t` plus introspection callbacks; most zone entry points simply forward to `mi_malloc`, `mi_calloc`, `mi_realloc`, `mi_malloc_aligned`, `mi_cfree`, `mi_good_size`, `mi_stats_print`, and `mi_collect`.
- `zone_size` defensively returns 0 for pointers outside mimalloc heap regions, preventing accidental claims over foreign allocations.
- Two strategies exist: with `MI_OSX_INTERPOSE` and `MI_SHARED_LIB_EXPORT`, a large interpose table overrides `malloc_*` and `malloc_zone_*` symbols directly; otherwise a constructor registers the mimalloc zone and reorders/unregisters default and purgeable zones.
- `mi_get_default_zone` differs by mode: the interpose path lazily ensures registration of `mi_malloc_zone`, while the non-interpose path queries the current zone list.
- Several APIs are intentionally stubbed or conservative (`zone_destroy`, lock/log routines, statistics fields), indicating compatibility priority over perfect zone emulation.
- Integration role: this is platform-specific glue for making mimalloc the process allocator on macOS in a way compatible with Apple’s zone-based allocator API.
- Dependencies include core mimalloc allocation/stat APIs, `_mi_os_page_size`, `mi_is_in_heap_region`, and many macOS malloc-zone symbols.
- Risk: comments explicitly note robustness issues if allocations occurred before zone takeover; interposition is presented as safer than pure zone registration.
- Risk: introspection/statistics are incomplete, so tooling expecting full libmalloc semantics may see degraded diagnostics.
- Study note: this file is about process integration, not allocation mechanics; pair it with `prim/osx/prim.c` and generic init hooks.

## `sources/mold/third-party/mimalloc/src/prim/osx/prim.c`
Purpose: macOS primitive backend selector.

- The file does not implement primitives directly; it includes `../unix/prim.c`.
- Integration role: macOS uses the generic Unix `mmap` backend for virtual memory primitives, while macOS-specific allocator override logic lives separately in `alloc-override-zone.c`.
- Dependency is purely textual inclusion, so macOS inherits all Unix primitive behavior plus Apple-specific preprocessor branches inside that file.
- Study note: platform behavior for macOS memory management should be researched in `prim/unix/prim.c`, not here.

## `sources/mold/third-party/mimalloc/src/prim/prim.c`
Purpose: compile-time dispatcher selecting one platform primitive backend and supplying generic process-lifecycle and allocator-init fallbacks.

- OS selection is preprocessor-driven: Windows, Apple, WASI, Emscripten, else Unix.
- When a backend does not define `MI_PRIM_HAS_PROCESS_ATTACH`, this file installs generic process attach/detach hooks using constructor/destructor attributes or a C++ static object to call `_mi_process_load`/`_mi_process_done`.
- When a backend does not define `MI_PRIM_HAS_ALLOCATOR_INIT`, it provides default no-op implementations for `_mi_is_redirected`, `_mi_allocator_init`, and `_mi_allocator_done`.
- Integration role: this is the only translation-unit entry that chooses the low-level backend and normalizes missing lifecycle hooks.
- Risk: behavior depends heavily on toolchain-specific constructor ordering; comments acknowledge this is “best effort” outside explicit backend support.
- Study note: this file is small but important because it defines where process initialization originates on non-Windows/non-specialized builds.

## `sources/mold/third-party/mimalloc/src/prim/unix/prim.c`
Purpose: Unix/POSIX primitive backend implementing virtual memory, environment/random access, timing, process info, huge pages, and pthread-based thread teardown.

- `_mi_prim_mem_init` discovers page size and physical memory via `sysconf`, sets 2 MiB as default large page size, detects overcommit, marks partial-free/virtual-reserve support, and may disable transparent huge pages with `prctl`.
- Syscall wrappers (`mi_prim_open/read/close/access`) intentionally bypass libc wrappers on some systems to avoid allocator recursion during initialization.
- `unix_mmap` and `unix_mmap_prim` implement anonymous mapping with alignment hints, BSD/Solaris alignment flags, high-address hinting, large-page flags, and THP/`madvise` follow-up.
- `_mi_prim_alloc`, `_mi_prim_free`, `_mi_prim_commit`, `_mi_prim_decommit`, `_mi_prim_reset`, and `_mi_prim_protect` are the VM core used by `os.c`.
- Huge OS page allocation uses `unix_mmap(..., large_only=true, ...)` plus optional NUMA binding through `mbind` where available.
- NUMA queries are platform-specific: Linux via `getcpu` and `/sys/devices/system/node`, FreeBSD via `cpuset`/`sysctl`, DragonFly via topology sysctls, otherwise trivial single-node fallbacks.
- `_mi_prim_process_info` gathers CPU time, page faults, RSS, and on macOS current RSS through Mach APIs.
- `_mi_prim_getenv` prefers direct `environ` scanning to stay usable before full CRT init; fallback `getenv` mode is guarded by `_mi_preloading()`.
- `_mi_prim_random_buf` uses platform-specific secure sources: `CCRandomGenerateBytes`, `arc4random_buf`, `getrandom` syscall, or `/dev/urandom`.
- Pthread integration mirrors the Emscripten pattern with a TLS key invoking `_mi_thread_done`.
- Risk: large-page and THP behavior is highly OS/configuration dependent; this file contains many graceful fallbacks but also many platform branches that can diverge subtly.
- Risk: `_mi_prim_numa_node_count` on Linux probes node paths with `_mi_snprintf` and `access`, a simple but somewhat ad hoc discovery method.
- Study note: this is the main portability implementation for Linux/BSD/macOS memory semantics; most non-Windows behavior stems from here.

## `sources/mold/third-party/mimalloc/src/prim/wasi/prim.c`
Purpose: WASI/WebAssembly primitive backend using `sbrk` or `memory.grow`, with no real VM controls.

- `_mi_prim_mem_init` mirrors Emscripten/WASM constants: 64 KiB pages, 16-byte granularity, no overcommit, no partial free, no virtual reserve.
- `_mi_prim_free` is a no-op because the WASI heap cannot shrink.
- Allocation is via `mi_memory_grow` and `mi_prim_mem_grow`; depending on configuration this uses `sbrk` or `__builtin_wasm_memory_grow`.
- Aligned growth is best-effort: it locks, reads current heap end, overgrows enough for alignment, then aligns within the result. If another thread races the grow, it may waste space and fail.
- Commit/decommit/reset/protect are all no-ops; huge pages and NUMA are unsupported.
- Output uses `fputs(stderr)`, env lookup uses guarded `getenv`, and randomness is entirely unavailable (`_mi_prim_random_buf` returns false).
- Integration role: provides just enough primitive API for mimalloc to work in a linear-memory environment without reclaim.
- Risk: aligned allocation can permanently waste memory on races because memory cannot shrink back.
- Risk: no secure randomness means `random.c` will always fall back to weak seeding on this backend.
- Study note: unlike Emscripten, this backend owns memory growth itself rather than delegating to another allocator.

## `sources/mold/third-party/mimalloc/src/prim/windows/etw.h`
Purpose: generated Event Tracing for Windows header for the `microsoft-windows-mimalloc` provider.

- The file is mostly Message Compiler boilerplate that abstracts ETW registration, enablement checks, provider traits, and event write macros across user-mode and kernel-mode builds.
- Provider GUID is `138f4dbb-ee04-4899-aa0a-572ad4475779`; two event descriptors are declared: `ETW_MI_ALLOC` and `ETW_MI_FREE`.
- Core generated infrastructure includes `MCGEN_TRACE_CONTEXT`, `McGenControlCallbackV2`, `McGenEventRegister`, `McGenEventUnregister`, `McGenEventWrite`, and enablement-bit handling macros.
- The actual mimalloc-facing surface is `EventRegistermicrosoft_windows_mimalloc`, `EventUnregistermicrosoft_windows_mimalloc`, `EventWriteETW_MI_ALLOC(Address, Size)`, and `EventWriteETW_MI_FREE(Address, Size)`.
- `MCGEN_*` override macros allow integrators to substitute alternate ETW APIs, but must remain simple identifiers; the header intentionally emits compile-time validation errors for bad overrides.
- Integration role: Windows-specific telemetry ABI/header, likely included by another source that emits allocation/free events.
- Risk: this is generated code with many ABI/toolchain assumptions (`__declspec`, ETW SDK types, warning pragmas); it is not portable beyond Windows.
- Study note: no allocator logic lives here, but it is relevant for binary/tooling behavior because it fixes provider IDs, event IDs, and payload shapes.

## `sources/mold/third-party/mimalloc/src/prim/windows/prim.c`
Purpose: Windows primitive backend implementing `VirtualAlloc`-based memory management, huge/large page enablement, NUMA queries, process/thread lifecycle hooks, and optional redirection integration.

- `_mi_prim_mem_init` discovers page size/allocation granularity, virtual address bits, physical memory, dynamically binds `VirtualAlloc2`, `NtAllocateVirtualMemoryEx`, NUMA APIs, and enables large pages if options request them.
- Allocation paths are layered: `win_virtual_alloc_prim_once`, `win_virtual_alloc_prim`, and `win_virtual_alloc` add high-address hints, `VirtualAlloc2` alignment, retry-on-OOM behavior, and optional `MEM_LARGE_PAGES`.
- `_mi_prim_alloc`, `_mi_prim_free`, `_mi_prim_commit`, `_mi_prim_decommit`, `_mi_prim_reset`, and `_mi_prim_protect` provide the VM interface expected by `os.c`.
- Huge-page allocation uses `_mi_prim_alloc_huge_os_pagesx`, preferring `NtAllocateVirtualMemoryEx` for 1 GiB nonpaged huge pages and falling back to `VirtualAlloc2`/`VirtualAlloc`.
- NUMA discovery uses modern or legacy Windows APIs depending on availability.
- Output bypasses CRT fragility by writing directly to the console or redirected stderr handle with `WriteConsoleA`/`WriteFile`.
- Randomness prefers BCrypt dynamically, with optional `RtlGenRandom` build-time choice.
- Lifecycle support is extensive: `DllMain` for shared builds, TLS callback section tricks for static builds, and FLS-based thread-finalization fallback for deprecated configurations.
- Shared-library redirection mode (`MI_SHARED_LIB` and not `MI_WIN_NOREDIRECT`) exports `_mi_redirect_entry` and forwards allocator-init/done to an external redirection module.
- Integration role: this is the deepest Windows portability and process-integration layer; it defines both VM semantics and how mimalloc hooks process/thread events on Windows.
- Risk: Windows allocation/free alignment fallback is delicate. `_mi_prim_free` may need to recover `AllocationBase` with `VirtualQuery` if a pointer inside a larger reserved region was returned.
- Risk: OOM retry logic is option-driven and only applies to specific allocation classes; behavior under heavy memory pressure is intentionally nontrivial.
- Study note: if investigating Windows-specific bugs, this file and `os.c` must be read together because metadata such as `memid.mem.os.base` is critical.

## `sources/mold/third-party/mimalloc/src/random.c`
Purpose: internal pseudorandom generator and seeding logic, using ChaCha20 to avoid libc/OS RNG costs and locks while preserving security-sensitive unpredictability.

- `MI_CHACHA_ROUNDS` is set to 20; the implementation uses the original 64-bit nonce/counter ChaCha layout.
- Core primitives are `rotl`, `qround`, `chacha_block`, `chacha_next32`, `read32`, `chacha_init`, and `chacha_split`.
- Public/random-facing APIs are `_mi_random_init`, `_mi_random_init_weak`, `_mi_random_reinit_if_weak`, `_mi_random_split`, `_mi_random_next`, and `_mi_os_random_weak`.
- The OS only seeds the generator through `_mi_prim_random_buf`; after initialization, all draws come from the local ChaCha state in `mi_random_ctx_t`.
- Weak fallback seeding mixes ASLR (`&_mi_os_random_weak`), current clock, and `_mi_random_shuffle`; it marks `ctx->weak = true` so callers can later reinitialize with strong randomness.
- Integration role: supplies per-heap/page secret keys and randomized behaviors used elsewhere, including secure free-list shuffling and pointer/cookie hardening.
- Dependencies are modest: primitive randomness/time hooks plus `_mi_memcpy`/`memset`.
- Risk: on backends without secure randomness support, allocator security features degrade to time/ASLR-derived entropy until reinitialized.
- Study note: `chacha_split` is important because it derives new contexts by changing nonce only, keeping stream separation explicit and cheap.
