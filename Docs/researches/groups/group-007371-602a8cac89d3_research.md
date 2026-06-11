## `sources/lttng-ust/src/common/ringbuffer/ring_buffer_frontend.c`
- Purpose: main slow-path/control logic for UST ring buffers: channel/buffer creation and teardown, reader access, timer-driven flush/wakeup, sub-buffer switching, reservation fallback, delivery, and diagnostics.
- Important symbols: `lib_ring_buffer_reset`, `channel_create`, `channel_destroy`, `lib_ring_buffer_get_subbuf`/`put_subbuf`, `lib_ring_buffer_snapshot`, `lib_ring_buffer_reserve_slow`, `lib_ring_buffer_switch_slow`, `lib_ring_buffer_check_deliver_slow`, timer helpers around `LTTNG_UST_RB_SIG_*`, and crash-dump ABI setup in `init_crash_abi`.
- Dependencies/configuration: driven by `struct lttng_ust_ring_buffer_config` callbacks (`buffer_begin/end`, `record_header_size`, clock read, header field locators), shared-memory helpers from `shm.h`, atomics via `vatomic.h`/URCU, CPU topology from `smp.h`, and backend helpers from `backend.h`/`frontend.h`.
- Integration role: bridges channel metadata/control-plane setup with the backend page storage and the consumer/sessiond side through exported shm fds, wakeup pipes, and a crash ABI layout describing in-memory buffer structures.
- Risks: correctness is dominated by memory ordering and retry loops; many paths assume exactly one active reader; timer teardown relies on a dedicated signal thread and quiescent-state handshake; partial writer failure between reserve/commit can stall a sub-buffer and force event drops.
- Study notes: read this alongside backend ownership/id helpers and commit-counter semantics; the comments around reserve/commit imbalance, `cc_sb` two-phase delivery, and lazy padding are key to understanding overwrite/discard behavior.

## `sources/lttng-ust/src/common/ringbuffer/ringbuffer-config.h`
- Purpose: defines the ring-buffer configuration contract and callback ABI used by clients and slow-path control code.
- Important symbols: `struct lttng_ust_ring_buffer_client_cb`, `struct lttng_ust_ring_buffer_config`, allocation/sync/mode/output/backend/wakeup enums, reservation flags, and `lib_ring_buffer_check_config()`.
- Dependencies/configuration: depends on public UST headers for compiler/tracer types and exposes callback signatures that other ringbuffer code assumes are constant and inline-optimizable.
- Integration role: central declarative configuration object passed into channel creation and embedded in channel/backend state; also carries `client_type`/`cb_ptr` for cross-address-space consumer callback lookup.
- Risks: ABI-sensitive structure layout and enum choices; invalid config pairings are only minimally validated here; callbacks are mandatory for correctness, especially clock read and header sizing.
- Study notes: the comments explaining `alloc`/`sync` pairings and wakeup modes are the best map for why the frontend branches so heavily on configuration.

## `sources/lttng-ust/src/common/ringbuffer/shm.c`
- Purpose: implements shared-memory object tables, per-object fd/wakeup setup, mmap/allocation, NUMA-aware placement, and teardown for channels and streams.
- Important symbols: `shm_object_table_create`, `shm_object_table_alloc`, `_shm_object_table_alloc_shm`, `_shm_object_table_alloc_mem`, `shm_object_table_append_shm`, `shm_object_table_append_mem`, `shm_object_table_destroy`, `zalloc_shm`, `align_shm`, and `zero_file`.
- Dependencies/configuration: uses POSIX shm/file APIs, `pipe2` wakeup pipes, optional `libnuma`, `lttng_ust_map_populate*` behavior, and fd-tracker hooks from `lttng/ust-fd.h`.
- Integration role: provides the storage substrate underlying ring-buffer channel and stream mappings, plus the wait/wakeup fds the frontend exposes to readers/consumers.
- Risks: allocation/teardown is fd-heavy and error-path-sensitive; ownership differs between app and consumer flows; `zalloc_shm` is explicitly not thread-safe; preallocation can be expensive but avoids SIGBUS.
- Study notes: the distinction between `SHM_OBJECT_MEM` and `SHM_OBJECT_SHM`, and between append-vs-alloc APIs, mirrors producer-side creation versus consumer-side attach paths.

## `sources/lttng-ust/src/common/ringbuffer/shm.h`
- Purpose: public internal interface for shared-memory handle/object-table operations plus safe typed dereferencing of shared-memory references.
- Important symbols: `shmp`, `shmp_index`, `set_shmp`, `_shmp_offset`, fd getters/closers, and declarations for table allocation/append/destroy helpers.
- Dependencies/configuration: relies on `DECLARE_SHMP` unions from `shm_internal.h` and object table layout from `shm_types.h`.
- Integration role: all ringbuffer code uses these helpers to traverse shared-memory-resident structures without trusting raw offsets from potentially untrusted peers.
- Risks: safety depends on bounds checks in `_shmp_offset`; callers still need to handle `NULL` everywhere; close helpers mutate stored fds in-place.
- Study notes: `shmp`/`shmp_index` are central idioms throughout the ringbuffer codebase and encode the security boundary around shared memory references.

## `sources/lttng-ust/src/common/ringbuffer/shm_internal.h`
- Purpose: defines the low-level shared-memory reference representation and typed-reference declaration macro.
- Important symbols: `struct shm_ref` with volatile `index`/`offset`, and `DECLARE_SHMP(type, name)`.
- Dependencies/configuration: used by `shm_types.h` and any structure embedding typed shm references.
- Integration role: forms the ABI for referencing objects inside a shared-memory object table without using raw pointers across processes.
- Risks: field layout is effectively ABI-sensitive; volatile alone does not provide synchronization, so correctness depends on external ordering rules.
- Study notes: the union macro is what lets code write `ref._type` at compile time while storing only index/offset at runtime.

## `sources/lttng-ust/src/common/ringbuffer/shm_types.h`
- Purpose: declares core shared-memory object, object-table, and handle types.
- Important symbols: `enum shm_object_type`, `struct shm_object`, `struct shm_object_table`, and `struct lttng_ust_shm_handle`.
- Dependencies/configuration: includes `shm_internal.h` for typed channel references.
- Integration role: these structures are the in-process bookkeeping around mmapped channel/stream regions and associated fds.
- Risks: `allocated_len` doubles as allocator cursor and append size; misuse can corrupt reference calculations.
- Study notes: `handle->chan` is hardcoded as object 0, offset 0 in multiple frontend paths, so this layout assumption is important.

## `sources/lttng-ust/src/common/ringbuffer/vatomic.h`
- Purpose: wraps URCU atomics behind ringbuffer-specific helpers for values whose access mode depends on buffer synchronization policy.
- Important symbols: `union v_atomic`, `v_read`, `v_load`, `v_set`, `v_store`, `v_add`, `v_inc`, `_v_dec`, `v_cmpxchg`.
- Dependencies/configuration: assumes `config->sync != RING_BUFFER_SYNC_PER_CPU` for all exposed operations in this file; uses `urcu/uatomic.h`.
- Integration role: used throughout frontend/backend code for commit counters, offsets, and statistics without hard-coding atomic primitives at call sites.
- Risks: assertions document that these helpers are not valid for per-CPU sync mode; callers must pick the right primitive and memory order.
- Study notes: despite the union comment mentioning atomic vs non-atomic access, this header currently exposes the shared-buffer side; look for separate fast-path handling for per-CPU mode elsewhere.

## `sources/lttng-ust/src/common/safe-snprintf.h`
- Purpose: small internal API for the custom safe snprintf implementation.
- Important symbols: `ust_safe_vsnprintf`, `ust_safe_snprintf`.
- Dependencies/configuration: printf-format attribute is preserved on `ust_safe_snprintf`.
- Integration role: front-ends internal formatting needs without depending on libc stdio internals or potentially unsafe global FILE state.
- Risks: only declares the API; behavior details live in the vendored snprintf implementation.
- Study notes: this is a thin facade over the `common/snprintf/` subtree.

## `sources/lttng-ust/src/common/smp.c`
- Purpose: discovers and caches the number/range of possible CPUs, primarily from sysfs with fallbacks.
- Important symbols: `get_possible_cpus_array_len`, `get_possible_cpu_mask_from_sysfs`, `get_max_cpuid_from_mask`, `get_num_possible_cpus_fallback`, and cache updater `update_possible_cpus_array_len_cache`.
- Dependencies/configuration: reads `/sys/devices/system/cpu/*`, uses `sysconf(_SC_NPROCESSORS_CONF)` as fallback, and logs close failures.
- Integration role: ringbuffer channel creation and per-CPU iteration rely on this to size arrays and validate CPU indices for stream/buffer lookup.
- Risks: assumes CPU ids are contiguous up to max id; cache is process-global and never refreshed, so hotplug changes after initialization are not reflected here.
- Study notes: the comments explain why raw `sysconf` is insufficient on Linux, especially with libc and affinity-mask quirks.

## `sources/lttng-ust/src/common/smp.h`
- Purpose: declarations for CPU-topology helpers and a `for_each_possible_cpu` macro.
- Important symbols: `LTTNG_UST_CPUMASK_SIZE`, all `get_*cpu*` prototypes, and `for_each_possible_cpu(cpu)`.
- Dependencies/configuration: consumed by ringbuffer code and other per-CPU facilities.
- Integration role: central header for CPU-count discovery abstractions.
- Risks: macro iteration calls `get_possible_cpus_array_len()` in loop condition, so correctness depends on cached stability.
- Study notes: pairs directly with `smp.c`; the hidden visibility marks this as internal ABI only.

## `sources/lttng-ust/src/common/snprintf/fflush.c`
- Purpose: internal flush routine for the custom stdio/snprintf subsystem.
- Important symbols: `ust_safe_fflush`, `__sflush`.
- Dependencies/configuration: operates on `LTTNG_UST_LFILE` and write callbacks from `local.h`/`various.h`.
- Integration role: used by buffered output paths in `vfprintf.c`/`fvwrite.c`.
- Risks: all error signaling is via FILE flags and `EOF`; only write-capable streams are supported; global “flush all files” behavior is stubbed out.
- Study notes: this is a minimal vendored stdio subset, not a full libc implementation.

## `sources/lttng-ust/src/common/snprintf/fileext.h`
- Purpose: defines private FILE-extension storage for ungetc and wide-char state.
- Important symbols: `struct __lttng_ust_sfileext`, `_EXT`, `_UB`, `_FILEEXT_INIT`, `_FILEEXT_SETUP`.
- Dependencies/configuration: depends on `struct __lttng_ust_sbuf` and `struct wchar_io_data`.
- Integration role: lets stack-local `LTTNG_UST_LFILE` objects carry enough extension state for the custom formatter.
- Risks: macro-heavy initialization assumes callers provide valid storage lifetime.
- Study notes: used directly in `snprintf.c` when constructing a temporary string-backed file object.

## `sources/lttng-ust/src/common/snprintf/floatio.h`
- Purpose: declarations/constants for optional floating-point dtoa helpers in the vendored printf implementation.
- Important symbols: `MAXEXP`, `MAXFRACT`, `MAXEXPDIG`, `__hdtoa`, `__hldtoa`, `__ldtoa`.
- Dependencies/configuration: gated by `FLOATING_POINT` in `vfprintf.c`, which is currently commented out there.
- Integration role: documents the expected helper interface if floating-point formatting is enabled.
- Risks: if floating-point support is re-enabled, these helpers become hard dependencies; buffer-size assumptions are enforced with a preprocessor error.
- Study notes: visible code suggests current builds likely exclude float formatting.

## `sources/lttng-ust/src/common/snprintf/fvwrite.c`
- Purpose: bulk write engine for the custom stdio layer, handling unbuffered, fully buffered, line-buffered, and string-backed streams.
- Important symbols: `__sfvwrite`.
- Dependencies/configuration: relies on `LTTNG_UST_LFILE` flags, `ust_safe_fflush`, and `struct __lttng_ust_suio`.
- Integration role: lower-level output path used by `ust_safe_vfprintf`.
- Risks: behavior differs significantly by flag combinations; string streams can realloc dynamically in `__SALC|__SSTR` mode; errors are latched via `__SERR`.
- Study notes: the fully buffered `__SSTR` special case explains how `snprintf` can report required length even if the backing buffer is too small.

## `sources/lttng-ust/src/common/snprintf/fvwrite.h`
- Purpose: declares the vectored-I/O structures and writer function for the custom formatter.
- Important symbols: `struct __lttng_ust_siov`, `struct __lttng_ust_suio`, `__sfvwrite`.
- Dependencies/configuration: shared by `vfprintf.c` and `fvwrite.c`.
- Integration role: small internal ABI for batched output emission.
- Risks: `uio_resid` is `int`, so callers must keep aggregate sizes within that range.
- Study notes: the design mirrors BSD stdio internals rather than POSIX `writev` directly.

## `sources/lttng-ust/src/common/snprintf/local.h`
- Purpose: private stdio-internal declarations and helper macros for the vendored formatter stack.
- Important symbols: prototypes like `__swsetup`, `__sflush`, `_SET_ORIENTATION` consumers, `cantwrite`, `HASUB`/`FREEUB`, `HASLB`/`FREELB`.
- Dependencies/configuration: aggregates `various.h`, `wcio.h`, and `fileext.h`.
- Integration role: common internal header across the `snprintf/` implementation.
- Risks: some declarations point to functionality that is stubbed or absent in the visible subset; callers must avoid paths requiring full stdio initialization.
- Study notes: the file makes clear this is adapted from BSD stdio internals, not a standalone formatter designed from scratch.

## `sources/lttng-ust/src/common/snprintf/mbrtowc_sb.c`
- Purpose: single-byte `mbrtowc` substitute for the custom formatter.
- Important symbols: `ust_safe_mbrtowc`.
- Dependencies/configuration: ignores `mbstate_t` and treats bytes as direct wchar values.
- Integration role: format-string scanning in `vfprintf.c` uses it to locate `%` safely without libc multibyte complexity.
- Risks: only correct for single-byte encodings; returns `(size_t)-1` when `n == 0`, but otherwise intentionally simplified.
- Study notes: “sb” is literal here: this is not a general multibyte implementation.

## `sources/lttng-ust/src/common/snprintf/snprintf.c`
- Purpose: top-level snprintf wrappers building a temporary string-backed `LTTNG_UST_LFILE` and delegating to `ust_safe_vfprintf`.
- Important symbols: `ust_safe_vsnprintf`, `ust_safe_snprintf`, `DUMMY_LEN`.
- Dependencies/configuration: depends on `local.h`, `safe-snprintf.h`, and the FILE-extension setup macros.
- Integration role: main user-facing entry point for the internal formatter API.
- Risks: clamps `size_t n` down to `INT_MAX` because internals use `int`; zero-length buffers are replaced by a dummy byte to avoid stdio edge cases.
- Study notes: the wrapper always NUL-terminates the buffer it actually uses, matching expected snprintf behavior.

## `sources/lttng-ust/src/common/snprintf/various.h`
- Purpose: defines the custom `LTTNG_UST_LFILE` structure, stdio flag bits, and formatter-visible helper declarations.
- Important symbols: `LTTNG_UST_LFILE`, `__S*` flag constants, `__sferror`, and declarations for `ust_safe_fflush`, `ust_safe_vfprintf`, `ust_safe_mbrtowc`.
- Dependencies/configuration: foundational header for the entire vendored snprintf subsystem.
- Integration role: replaces libc `FILE` internals with a self-contained ABI that the formatter controls.
- Risks: structure layout is tightly coupled to all helper code; not suitable as a public API.
- Study notes: this is the core data model to understand before reading `vfprintf.c`.

## `sources/lttng-ust/src/common/snprintf/vfprintf.c`
- Purpose: full custom `vfprintf` engine with integer/string formatting, positional arguments, width/precision parsing, buffered output, and optional but currently disabled float support.
- Important symbols: `ust_safe_vfprintf`, `__find_arguments`, `__grow_type_table`, formatting macros (`PRINT`, `PAD`, `GETARG`, etc.), and the local `union arg`.
- Dependencies/configuration: consumes almost every header in `snprintf/`; uses `mmap` for dynamic arg/type tables to avoid malloc reliance; float helpers are gated by `FLOATING_POINT`.
- Integration role: core implementation behind `ust_safe_snprintf`, likely used in logging/debug/error formatting across UST internals.
- Risks: large parser with many state flags; positional-argument handling is intricate and ABI-sensitive; overflow paths translate to `ENOMEM`; the visible `TP_MAXINT` case stores into `intmaxarg`, which is worth double-checking if `%n` with maxint types is exercised.
- Study notes: read in two passes: first format parsing/output flow, then positional-argument pre-scan/build. The comments explain why mmap is preferred over malloc/alloca here.

## `sources/lttng-ust/src/common/snprintf/wcio.h`
- Purpose: minimal wide-character I/O state support for the vendored stdio layer.
- Important symbols: `struct wchar_io_data`, `WCIO_GET`, `WCIO_GET_NONULL`, `_SET_ORIENTATION`, `WCIO_FREE`, `WCIO_INIT`.
- Dependencies/configuration: referenced through file extensions in `fileext.h`.
- Integration role: enough state to track stream orientation and ungetwc buffer behavior for formatter internals.
- Risks: macro-based mutation depends on extension storage being initialized first.
- Study notes: despite the wide-char scaffolding, the visible formatter largely uses the simplified single-byte path.

## `sources/lttng-ust/src/common/snprintf/wsetup.c`
- Purpose: ensures a custom FILE is writable and its write buffer fields are initialized consistently.
- Important symbols: `__swsetup`.
- Dependencies/configuration: uses `local.h` macros and `LTTNG_UST_LFILE` flags.
- Integration role: called by `cantwrite(fp)` in write paths before emitting output.
- Risks: deliberately asserts if buffering would need to be created dynamically (`_bf._base == NULL`); this subset expects callers to preconfigure buffers.
- Study notes: this reinforces that the vendored stdio is a constrained formatter backend, not a general stream library.

## `sources/lttng-ust/src/common/strutils.c`
- Purpose: string/glob helpers implementing star-only glob detection and matching with escaping.
- Important symbols: `strutils_is_star_glob_pattern`, `strutils_is_star_at_the_end_only_glob_pattern`, `strutils_star_glob_match`, and internal `strutils_test_glob_pattern`.
- Dependencies/configuration: pure string logic using `assert`, `strlen`-style semantics, and explicit length bounds.
- Integration role: utility code likely used by filtering or name-matching paths elsewhere in UST.
- Risks: only `*` globbing is supported; retry/backtracking logic is correct-looking but subtle; escaped terminal backslashes are treated as pattern termination.
- Study notes: the long inline example in `strutils_star_glob_match` is the best guide to the retry strategy.

## `sources/lttng-ust/src/common/strutils.h`
- Purpose: declarations for the star-glob utility helpers.
- Important symbols: the three exported `strutils_*` functions.
- Dependencies/configuration: internal hidden-visibility utility header.
- Integration role: exposes the matching helpers without leaking implementation details.
- Risks: none beyond the intentionally limited glob feature set.
- Study notes: pair with `strutils.c`; no extra behavior is hidden here.

## `sources/lttng-ust/src/common/testpoint.h`
- Purpose: defines inline assembler labels used as debugger-visible testpoints at critical race/side-effect locations.
- Important symbols: `TESTPOINT(label)`.
- Dependencies/configuration: pure macro, no runtime support.
- Integration role: sprinkled through ringbuffer frontend code to let external debuggers force or observe interesting interleavings.
- Risks: assembler-label naming is toolchain-sensitive; meant for low-level testing/debugging, not logic.
- Study notes: this is explicitly about race reproduction and observability after side effects.

## `sources/lttng-ust/src/common/tracepoint.h`
- Purpose: internal declarations for tracepoint probe registration queueing and lifecycle hooks between `liblttng-ust-tracepoint` and `liblttng-ust`.
- Important symbols: `lttng_ust_tp_probe_register_queue_release`, `...unregister...`, `...prune_release_queue`, `lttng_ust_tp_init`, `lttng_ust_tp_exit`, and default loglevel macro.
- Dependencies/configuration: comments explicitly mark these symbols as ABI between internal libraries and intentionally not hidden/public API.
- Integration role: shared internal binary interface for dynamic tracepoint provider hookup.
- Risks: ABI-sensitive exported names; callers must match signatures exactly across shared objects.
- Study notes: small header, but the comment about ABI scope is the important part.

## `sources/lttng-ust/src/common/tracer.h`
- Purpose: common tracer-level constants, client-type IDs, and internal transport/context/channel allocation APIs.
- Important symbols: CTF/TSDL magic/version macros, `enum lttng_client_types`, transport register/find APIs, dummy context helpers, `lttng_context_is_app`, and channel alloc/free helpers.
- Dependencies/configuration: pulls in `common/events.h`; also extends ringbuffer reservation flags with tracer-specific bits.
- Integration role: cross-cutting internal header connecting event/tracer infrastructure to transport implementations and context providers.
- Risks: client type enum is consumer-facing glue, so value stability matters; many functions are internal ABI despite hidden visibility.
- Study notes: useful as the “registry” header for transports and channel/common allocations, not for ringbuffer mechanics directly.

## `sources/lttng-ust/src/common/ust-context-provider.h`
- Purpose: defines the ABI for pluggable context providers and app context callback data.
- Important symbols: `struct lttng_ust_ctx_value`, `struct lttng_ust_context_provider`, `struct lttng_ust_app_context`, and register/unregister functions.
- Dependencies/configuration: uses public event types plus internal dynamic-type enum.
- Integration role: lets probes or integrations provide custom context fields whose size/record/value functions plug into UST event recording.
- Risks: explicitly ABI-sensitive; structures must only grow by appending fields and consumers must inspect `struct_size` before using newer tail fields.
- Study notes: the comments are strong ABI guidance; this file matters for JNI/external integrations even though it lives under `common/`.

## `sources/lttng-ust/src/common/ustcomm.c`
- Purpose: implements UNIX-socket transport between UST and sessiond/consumer, including plain messages, fd passing, registration messages, and event/enum/channel schema serialization.
- Important symbols: socket helpers (`ustcomm_connect_unix_sock`, `...create...`, `...listen...`, `...recv/send...`), app command helpers, `ustcomm_send_reg_msg`, and serializers/registrars for events, enums, channels, and optional counter keys.
- Dependencies/configuration: uses `ustcomm.h` wire structs, SCM_RIGHTS ancillary data, UST ctl/event/type metadata, fd tracker APIs, and dynamic-type/enum/session helpers.
- Integration role: this is the control-plane bridge from in-process UST objects to sessiond’s registration and management protocol, including serialization of nested field schemas into ctl wire representations.
- Risks: wire-format correctness is critical; many paths assume exact message sizes and packed layouts; payload/ancillary sizes are capped; serialization of nested/dynamic types is subtle and tightly coupled to the consumer-side decoder.
- Study notes: the most important local logic is the recursive field/type serialization (`count_*`, `serialize_*`) and the separation between transport-level I/O helpers and higher-level registration RPCs.

## `sources/lttng-ust/src/common/ustcomm.h`
- Purpose: internal protocol header for UST/sessiond communication, defining socket helpers, packed message layouts, limits, and registration APIs.
- Important symbols: timeout/listen/payload constants, `struct ustcomm_sock`, packed wire structs such as `lttng_ust_ctl_reg_msg`, `ustcomm_ust_msg_header`, `ustcomm_ust_reply`, notify message/reply structs, and function prototypes.
- Dependencies/configuration: depends on public UST ABI/control headers and uses static asserts to lock structure sizes.
- Integration role: binary contract for the control channel and notification path, especially schema registration and fd-passing limits.
- Risks: packed structure sizes and field order are ABI-critical; changing constants like payload limits or fd counts affects protocol behavior.
- Study notes: the static asserts and fixed-size padding unions are the clearest indication that this file is protocol, not just convenience declarations.

## `sources/lttng-ust/src/common/utils.c`
- Purpose: small retrying read helper.
- Important symbols: `lttng_ust_read`.
- Dependencies/configuration: wraps `read(2)` and retries on `EINTR`.
- Integration role: shared utility for internal code that needs “read exactly until EOF/error/len consumed” semantics without duplicating loops.
- Risks: uses pointer arithmetic on `void *buf`, relying on compiler extensions; returns short reads only when underlying read stops progressing.
- Study notes: minimal helper, but its semantics are “best effort full read,” not a strict `readn` that errors on EOF.

## `sources/lttng-ust/src/common/utils.h`
- Purpose: utility declarations plus architecture-aware bit-scan and “count order” helpers.
- Important symbols: `lttng_ust_read`, `lttng_ust_fls_u32/u64/ulong`, `lttng_ust_get_count_order_u32/u64/ulong`.
- Dependencies/configuration: uses architecture macros from `lttng/ust-arch.h` and `CAA_BITS_PER_LONG`; provides x86/amd64 asm fast paths with portable fallbacks.
- Integration role: supports size/order calculations used elsewhere, e.g. activity timestamp bit sizing in ringbuffer code.
- Risks: inline asm paths are arch-specific; fallback logic assumes standard integer widths; header guard closes with bare `#endif`, so consumers must rely on current source exactness.
- Study notes: `get_count_order_*` computes ceil(log2(count)), which is the semantic detail relevant to ringbuffer timestamp compression heuristics.

## `sources/lttng-ust/src/common/wait.h`
- Purpose: tiny polling-based timeout wait macro.
- Important symbols: `wait_cond_interruptible_timeout`.
- Dependencies/configuration: uses `poll(NULL, 0, 10)` loops and expects `errno`/`ETIMEDOUT`.
- Integration role: generic internal wait primitive for condition polling without more elaborate synchronization machinery.
- Risks: macro evaluates `_cond` repeatedly; fixed 10 ms granularity trades latency for simplicity; requires surrounding includes/environment for `errno`.
- Study notes: this is intentionally simple and coarse, suitable for control-plane waits rather than high-performance data paths.
