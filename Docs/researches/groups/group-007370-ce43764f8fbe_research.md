## `sources/lttng-ust/src/common/events.h`
- Central internal tracing model header. It defines UST-side session/channel/event/enabler/private structs, bytecode containers, context fields, counter key metadata, hash table wrappers, and transport registration types that other tracer components build against.
- ABI-relevant pieces include `union lttng_ust_abi_args`, `struct lttng_ust_abi_objd_ops`, `struct lttng_ust_bytecode_node`, context/event/channel private layouts, and inline type-casting helpers like `lttng_ust_get_type_integer()`. `lttng_ust_dl_update()` is explicitly marked as ABI between `liblttng-ust` and `liblttng-ust-dl`.
- Important integration points are the enabler hierarchy (`lttng_event_enabler_common` plus recorder/notifier/counter specializations), event private objects, `lttng_transport` / `lttng_counter_transport`, and the inline selectors `lttng_get_event_ht_from_enabler()` / `lttng_get_event_list_head_from_enabler()` that route behavior by enabler type.
- Dependencies are `urcu` intrusive lists/hash lists, public `lttng/ust-events.h`, and local macros/context-provider headers. Risks/study points: many weak refs and backward refs, compile-time feature gates for counters, several fixed-size token/key limits, and private/public object pairing means layout changes have broad impact.

## `sources/lttng-ust/src/common/getcpu.h`
- Provides the fast-path CPU selection helper used by per-CPU ring buffers and other CPU-affine logic.
- Key symbol is external ABI variable `lttng_ust_get_cpu_sym`, a function pointer override set by plugin/API code; `lttng_ust_get_cpu()` loads it with `CMM_LOAD_SHARED` and falls back to `lttng_ust_get_cpu_internal()`.
- Platform logic is compile-time split: Valgrind builds force CPU 0, Linux uses `sched_getcpu()` or `syscall(__NR_getcpu)`, FreeBSD/Cygwin always return 0.
- Integration role is small but critical: wrong values steer writers to wrong per-CPU buffers. Study the fallback semantics and the cost/accuracy tradeoff of returning CPU 0 on unsupported/error paths.

## `sources/lttng-ust/src/common/getenv.c`
- Implements cached, filtered environment-variable access for liblttng-ust, avoiding unsafe direct `getenv()` use from internal threads and constructors.
- Important data is `lttng_env[]`, which whitelists known variables and tags them `LTTNG_ENV_SECURE` vs `LTTNG_ENV_NOT_SECURE`; secure ones are refused for setuid/setgid binaries.
- `lttng_ust_getenv_init()` is lazy, mutex-protected initialization with explicit memory barriers around `lttng_ust_getenv_is_init`; `lttng_ust_getenv()` only returns cached entries for declared keys.
- Depends on pthreads, libc env APIs, URCU memory-order helpers, and logging. Risk: the cache never refreshes after init, so later `setenv()` changes are intentionally ignored.

## `sources/lttng-ust/src/common/getenv.h`
- Public-internal contract for the filtered environment cache.
- Exposes hidden-visibility `lttng_ust_getenv()` and `lttng_ust_getenv_init()`.
- The header comment explains the design constraint: internal library threads may race with app `setenv()`, so all lttng-ust env reads should go through this cache.
- Integration is simple but foundational; adding new env vars should happen by extending `getenv.c` rather than bypassing this API.

## `sources/lttng-ust/src/common/hash.h`
- Small helper header for hashing fixed-width machine words and `uint32_t` arrays, based on Bob Jenkins lookup3 mix/final routines.
- Main APIs are `lttng_hash_u32()`, `lttng_hashword2()`, and `lttng_hash_mix()`, with 32-bit vs 64-bit word-size specializations.
- Depends on `urcu/compiler.h` and `CAA_BITS_PER_LONG`; intended for internal hash-table indexing where power-of-two bucket sizing is assumed.
- Risks/study notes: this is non-cryptographic hashing, the 64-bit path hashes pointer-sized data by splitting into two 32-bit words, and misuse of `length` assertions would be a correctness bug.

## `sources/lttng-ust/src/common/jhash.h`
- Provides a variable-length byte-array hash (`jhash`) for strings and arbitrary binary keys, again derived from Jenkins lookup3.
- Core function is `hashlittle()`, with optimized branches for aligned little-endian 32-bit and 16-bit reads plus a byte-by-byte fallback.
- Notable implementation detail: the original fast tail path was deliberately removed in favor of a safer version that avoids out-of-bounds reads and is friendlier to Valgrind/ASan.
- Dependencies include endian macros from `lttng/ust-endian.h`. Study note: this is better suited than `hash.h` for event names and other variable-length identifiers.

## `sources/lttng-ust/src/common/logging.c`
- Implements lazy initialization of runtime debug logging and “abort on critical” behavior from environment variables.
- Global hidden state is `lttng_ust_log_level` and `lttng_ust_log_critical_action`, each initialized once via lock-free benign races because the env input is process-invariant.
- `lttng_ust_logging_init()` composes `lttng_ust_logging_log_level_init()` and `lttng_ust_logging_log_critical_action_init()`. It intentionally uses raw `getenv()` because logging must work before `getenv.c`’s filtered cache initializes.
- Integration role is support for macros in `logging.h`; risk is limited to first-use initialization order and env-driven behavior differences across processes.

## `sources/lttng-ust/src/common/logging.h`
- Defines the internal logging API, runtime enablement checks, and signal-safe log emission macros used across the tracer.
- Important pieces are log/critical-action enums, `lttng_ust_logging_debug_enabled()`, `lttng_ust_logging_abort_on_critical_enabled()`, and macros `DBG`, `WARN`, `ERR`, `CRIT`, `PERROR`, `BUG_ON`, `WARN_ON`.
- Dependencies are `patient.h` for retrying writes, `compat/tid.h`, `safe-snprintf.h`, URCU shared loads, and public `lttng/ust-utils.h` stringification helpers.
- Risks/study notes: logs are only emitted when debug is enabled; `CRIT` may `abort()`, macros embed file/line/function data, and signal-safety constraints explain the fixed buffer and write-only stderr path.

## `sources/lttng-ust/src/common/macros.h`
- Miscellaneous low-level helpers used broadly across the codebase.
- Important APIs/macros are `zmalloc_populate()`, `zmalloc()`, `max_t`, `min_t`, `LTTNG_ARRAY_SIZE`, `LTTNG_UST_CALLER_IP()`, and `lttng_ust_offsetofend()`.
- `zmalloc_populate()` encodes the page-table population policy difference between `malloc()+bzero()` and `calloc()`, which ties into mapping population features elsewhere.
- Risks: `max_t`/`min_t` use GNU statement expressions, `LTTNG_UST_CALLER_IP()` is architecture-special-cased for 32-bit PPC, and callers must understand the allocation semantics when “populate” is requested.

## `sources/lttng-ust/src/common/msgpack/msgpack.c`
- Implements a bounded MsgPack writer for metadata/capture payload serialization without dynamic allocation.
- Core writer state is `struct lttng_msgpack_writer`; key APIs encode maps, arrays, strings, blobs, integers, doubles, and nil/booleans while advancing `write_pos` inside a caller-provided buffer.
- The implementation carefully byteswaps numeric payloads to big-endian MsgPack format and supports both kernel and userspace builds via different includes/assert backends.
- Integration role is binary payload construction for tracing/event-notifier features. Risks: only lengths up to MsgPack `map16/array16/str16/bin32` are supported here, no automatic rollback on partial failure except explicit save/restore helpers, and nesting counters are debug assertions only.

## `sources/lttng-ust/src/common/msgpack/msgpack.h`
- Hidden-visibility interface for the MsgPack writer implementation.
- Declares `struct lttng_msgpack_writer` and the full serialization surface, including save/restore of writer position.
- Integration is explicit buffer ownership by caller; the library only mutates pointers and nesting counters.
- Study note: there is no reader/decoder here, only encoding support.

## `sources/lttng-ust/src/common/ns.h`
- Tiny constants header for namespace inode handling.
- Defines `enum ns_ino_state` sentinel values and `LTTNG_PROC_NS_PATH_MAX` for procfs namespace path sizing.
- The comments encode an ABI/format assumption about valid procfs inode ranges versus internal error states.
- Integration role is likely namespace cache/error tagging elsewhere; visible risk is any future kernel/procfs change invalidating the inode-range assumption.

## `sources/lttng-ust/src/common/patient.c`
- Implements retrying write/send helpers that handle `EINTR` and partial writes.
- `ust_patient_write()` and `ust_patient_send()` loop until the entire buffer is sent or a non-retry failure occurs; `ust_patient_writev()` mutates the supplied `iovec` array to advance through partial writes.
- Dependencies are just POSIX I/O/syscalls; this is used by logging and likely other control-plane write paths.
- Risks: `ust_patient_writev()` intentionally destructively updates `iov_base`/`iov_len`, so callers must not expect the original vector to remain intact.

## `sources/lttng-ust/src/common/patient.h`
- Hidden declarations for the retrying I/O helpers.
- Exposes `ust_patient_write`, `ust_patient_writev`, and `ust_patient_send`.
- Integration is low-level utility plumbing for signal-safe or robust output paths.
- Study note: this header uses `ssize_t`/`iovec` types directly, so include order matters in consumers.

## `sources/lttng-ust/src/common/populate.c`
- Interprets the `LTTNG_UST_MAP_POPULATE_POLICY` environment variable into a process-wide mapping prepopulation policy.
- Internal enum values are `POPULATE_NONE`, `POPULATE_CPU_POSSIBLE`, and `POPULATE_UNKNOWN`; lazy init caches the parsed result in `map_populate_policy`.
- `lttng_ust_map_populate_is_enabled()` and `_cpu_is_enabled()` currently reduce to boolean enablement, with `_cpu_is_enabled()` only validating non-negative CPUs for now.
- Integration role is in ring-buffer shared-memory allocation. Risks: init is unsynchronized but benign, unknown strings degrade to disabled with a warning, and future CPU-mask-aware behavior is only hinted at by comments.

## `sources/lttng-ust/src/common/populate.h`
- Hidden declarations for populate-policy queries.
- Exposes global and per-CPU policy checks.
- Consumers use this to decide whether shared-memory backing should be prefaulted/populated.
- Study note: this is policy-only; actual allocation behavior lives in ring-buffer/shm code.

## `sources/lttng-ust/src/common/procname.h`
- Inline helper to append `-ust` to the current thread/process name using pthread name APIs.
- `lttng_ust_setustprocname()` reads the current name, truncates if needed to keep within `LTTNG_UST_ABI_PROCNAME_LEN`, appends `LTTNG_UST_PROCNAME_SUFFIX`, then sets the new name.
- Depends on `compat/pthread.h` wrappers and `lttng/ust-abi.h` name-length constants.
- Risks: uses `sprintf()` into a fixed buffer but bounds are precomputed; failure paths return underlying pthread/sprintf errors.

## `sources/lttng-ust/src/common/ringbuffer-clients/clients.c`
- Registers and unregisters all built-in ring-buffer client transports.
- `lttng_ust_ring_buffer_clients_init()` calls each client init in a fixed order; `..._exit()` unwinds in reverse order.
- Integration role is startup/teardown orchestration for metadata plus overwrite/discard x per-CPU/per-channel x RT/non-RT transport variants.
- Study note: the order matters because transport registration is global and symmetric teardown is expected.

## `sources/lttng-ust/src/common/ringbuffer-clients/clients.h`
- Declares the transport-client registration surface and extends the generic ring-buffer callback table with packet-introspection helpers.
- Main type is `struct lttng_ust_client_lib_ring_buffer_client_cb`, which adds packet/timestamp/stream/discarded-event/packet-create callbacks atop `struct lttng_ust_ring_buffer_client_cb`.
- Also declares all init/exit/TLS-allocation entry points for metadata, overwrite, and discard client variants.
- Integration role is between concrete client templates and the generic tracer/ring-buffer registration machinery.

## `sources/lttng-ust/src/common/ringbuffer-clients/discard-channel-rt.c`
- Minimal variant-definition file for the discard, per-channel, RT-timer-wakeup transport.
- It sets preprocessor parameters like `RING_BUFFER_MODE_TEMPLATE`, `RING_BUFFER_ALLOC_TEMPLATE`, `LTTNG_CLIENT_TYPE`, and `LTTNG_CLIENT_WAKEUP`, then includes `template.h`.
- Integration is entirely via template instantiation; the resulting symbols are the init/exit/TLS hooks named by the macros.
- Study note: behavior differences from sibling files are compile-time only: discard mode, per-channel allocation, timer wakeup.

## `sources/lttng-ust/src/common/ringbuffer-clients/discard-channel.c`
- Template instantiation for discard mode with per-channel buffers and writer-driven wakeup.
- Macro set is identical in structure to the RT version, but `LTTNG_CLIENT_WAKEUP` is `RING_BUFFER_WAKEUP_BY_WRITER`.
- Integration and generated surface come from `template.h`.
- Useful comparison point for understanding which behaviors are parameterized versus shared.

## `sources/lttng-ust/src/common/ringbuffer-clients/discard-rt.c`
- Template instantiation for discard mode with per-CPU buffers and RT timer wakeup.
- Adds `RING_BUFFER_CLIENT_HAS_CPU_ID 1`, so packet headers generated by the template include CPU-derived stream-instance information.
- Depends on `getcpu`/per-CPU reservation through the generic template path.
- Study note: this is the first variant where CPU affinity materially affects on-disk packet metadata.

## `sources/lttng-ust/src/common/ringbuffer-clients/discard.c`
- Template instantiation for discard mode with per-CPU buffers and writer-driven wakeup.
- Same structure as `discard-rt.c`, but uses writer wakeups instead of periodic timer wakeups.
- Integration is via generated transport registration.
- Risk/study note: wakeup mode changes consumer latency/overhead tradeoffs without altering the shared packet/event header logic.

## `sources/lttng-ust/src/common/ringbuffer-clients/metadata-template.h`
- Specialized ring-buffer client template for metadata channels rather than event payloads.
- Defines metadata packet/header layouts, zero-sized record headers, fixed `RING_BUFFER_ALLOC_PER_CHANNEL` config, and channel ops for metadata packet creation, buffer begin/end, reserve/commit/write, availability, flush, and finalization checks.
- Important integration points are `client_buffer_begin()`/`client_buffer_end()` populating CTF metadata packet headers, `_channel_create()` using `lttng_ust_alloc_channel_buffer()` plus generic `channel_create()`, and transport registration through `lttng_transport_register()`.
- Risks/study notes: metadata uses no nested record header handling, only one buffer in availability calculations, and assumes packet-header writes fit within page constraints.

## `sources/lttng-ust/src/common/ringbuffer-clients/metadata.c`
- Concrete metadata transport instantiation.
- Supplies the mode/name/type macros and includes `metadata-template.h`.
- Integration result is the `lttng_ring_buffer_metadata_client_init/exit` pair and associated transport object.
- Study note: metadata is always discard-mode in this code path.

## `sources/lttng-ust/src/common/ringbuffer-clients/overwrite-channel-rt.c`
- Template instantiation for overwrite mode, per-channel allocation, timer wakeup.
- Behavior differs from discard variants primarily in buffer overflow semantics controlled by `RING_BUFFER_OVERWRITE`.
- Integration surface is generated by `template.h`.
- Good comparison point for understanding how overwrite/discard are separated at config level rather than duplicated in logic.

## `sources/lttng-ust/src/common/ringbuffer-clients/overwrite-channel.c`
- Template instantiation for overwrite mode, per-channel allocation, writer wakeup.
- Macro-only file; all logic is inherited from the shared client template.
- Integration and risks mirror the RT sibling except wakeup policy.
- Study note: filename-to-transport-name mapping comes from `RING_BUFFER_MODE_TEMPLATE_STRING`.

## `sources/lttng-ust/src/common/ringbuffer-clients/overwrite-rt.c`
- Template instantiation for overwrite mode, per-CPU allocation, timer wakeup.
- Enables CPU IDs in packet headers through `RING_BUFFER_CLIENT_HAS_CPU_ID`.
- Integration uses the same generic client callbacks with different configuration constants.
- Study note: per-CPU + overwrite is the most latency-oriented combination among the visible variants.

## `sources/lttng-ust/src/common/ringbuffer-clients/overwrite.c`
- Template instantiation for overwrite mode, per-CPU allocation, writer wakeup.
- Macro-only wrapper around `template.h`.
- Integration role is providing the default overwrite per-CPU transport registration and TLS allocator symbol names.
- Study note: behavior deltas versus `discard.c` are determined entirely by ring-buffer mode handling deeper in the frontend/backend.

## `sources/lttng-ust/src/common/ringbuffer-clients/template.h`
- Main event-data client template shared by overwrite/discard and per-CPU/per-channel variants.
- Defines packet header format, event header encoding logic (`compact` vs `large`, extended IDs/timestamps), channel-context serialization helpers, client callback table, transport ops, reserve/commit/write/string-copy paths, flush/finalization helpers, and registration boilerplate.
- Key dependencies are `events.h`, ring-buffer frontend/backend APIs, `clock.h`, bitfield helpers, and URCU TLS. `lttng_event_reserve()` bridges event recorder metadata to generic ring-buffer reservations and writes event headers immediately after reserve.
- Risks/study notes: header encoding is tightly coupled to `header_type`, event ID ranges, and timestamp overflow flags; TLS shadow-stack nesting is critical for reentrancy; and a large amount of behavior is compile-time-parameterized by macros from the thin wrapper `.c` files.

## `sources/lttng-ust/src/common/ringbuffer/api.h`
- Convenience include wrapper that assembles backend, frontend, and frontend inline API pieces for client code.
- The comment explains why `frontend_api.h` is only included from within client contexts: it depends on client static inlines.
- Integration role is structural, not behavioral.
- Study note: this file is a boundary marker for compile-time layering in the ring-buffer subsystem.

## `sources/lttng-ust/src/common/ringbuffer/backend.h`
- Public backend-side API for reading and writing ring-buffer storage and for string helpers used by client templates.
- Important exports are low-level reads (`lib_ring_buffer_read`, `_read_cstr`, backend-page/address helpers) plus inline fast-path writes `lib_ring_buffer_write`, `lib_ring_buffer_strcpy`, and `lib_ring_buffer_pstrcpy`.
- Depends on backend/frontend internals, SHM indirection, and cached backend-page lookup from the reservation context.
- Risks/study notes: the write helpers assume no cross-subbuffer writes, rely on prior reservation correctness, and string helpers have precise padding/null-termination semantics that affect trace ABI.

## `sources/lttng-ust/src/common/ringbuffer/backend_internal.h`
- Internal backend algorithms and data-manipulation helpers for subbuffer IDs, backend-page lookup, record counting, packet counters, noref ownership exchange, and optimized memcpy/memset behavior.
- Important concepts are subbuffer ID bit layout (`offset`, `noref`, `index`), `lib_ring_buffer_backend_get_pages()`, packet sequence counter management, and ownership/noref transitions used by writers and readers.
- Dependencies include SHM lookup helpers, `vatomic`, frontend types, and memory-order primitives. Many helpers are inline because they sit on hot paths.
- Risks/study notes: correctness depends heavily on atomic ordering and ID encoding invariants; `subbuffer_id_check_index()` limits buffer geometry on overwrite mode; and subtle concurrency bugs here would affect both reader/writer safety and crash-dump consistency.

## `sources/lttng-ust/src/common/ringbuffer/backend_types.h`
- Defines backend storage layouts for subbuffer pages, page indirection arrays, subbuffer IDs, per-location packet counters, per-buffer backend state, and per-channel backend state.
- ABI/binary-tooling relevance is high: these structs directly shape shared-memory layout, mmap offsets, crash-dump discoverability, and buffer metadata fields like discarded counts and timestamps.
- Important types are `lttng_ust_ring_buffer_backend_pages`, `..._subbuffer`, `..._counts`, `lttng_ust_ring_buffer_backend`, and `channel_backend`.
- Study notes: several fields are cacheline-padded or variable-length; `allocated` tracks lazy backing allocation; and `channel_backend.buf[]` is a flexible array of SHM refs to per-CPU/per-channel buffers.

## `sources/lttng-ust/src/common/ringbuffer/frontend.h`
- Frontend API for channel creation/destruction, reader-side subbuffer iteration, snapshots, consumer movement, reset/finalization checks, and exported counters.
- Key functions are `channel_create`, `channel_destroy`, `channel_get_ring_buffer`, `lib_ring_buffer_get_subbuf`/`put_subbuf`, snapshot helpers, and inline status/counter accessors.
- Integration role is the consumer/control-plane face of the ring buffer, complementing the producer-side inline API in `frontend_api.h`.
- Risks/study notes: reader correctness depends on required call ordering (`open_read`, snapshot/get_subbuf/put_subbuf, move_consumer), and comments explicitly tie memory ordering to finalization and CPU-iteration behavior.

## `sources/lttng-ust/src/common/ringbuffer/frontend_api.h`
- Producer-side fast-path inline API for reserve/switch/commit/enable-disable operations.
- Core logic is `lib_ring_buffer_reserve()`, which chooses the target buffer (using `lttng_ust_get_cpu()` for per-CPU mode), tries a fast-path reservation, takes subbuffer ownership, updates timestamps and offset atomically, and falls back to `lib_ring_buffer_reserve_slow()` when needed. `lib_ring_buffer_commit()` finalizes the record and may trigger delivery.
- Also defines recursion protection with TLS nesting counters, discard support via `lib_ring_buffer_try_discard_reserve()`, and channel/buffer record disable toggles.
- Risks/study notes: this is concurrency-critical code with strong assumptions about ownership, timestamp monotonicity, lazy padding, and cmpxchg ordering; reserve failures encode distinct conditions like disabled channel, oversized event, or no space.

## `sources/lttng-ust/src/common/ringbuffer/frontend_internal.h`
- Internal math and concurrency helpers for buffer/subbuffer offsets, timestamp overflow tracking, reserve/commit slow paths, reader pushing, ownership release, lazy padding, and delivery checks.
- Important helpers include `buf_offset`/`subbuf_offset` families, `save_last_timestamp()` and overflow checks, `lib_ring_buffer_reserve_push_reader()`, `lib_ring_buffer_clear_owner_lazy_padding()`, and `lib_ring_buffer_check_deliver()`.
- Dependencies are frontend/backend types plus SHM and atomic primitives. This file encodes much of the wait-free algorithm’s invariant machinery.
- Risks/study notes: many helpers rely on exact memory-order reasoning; 32-bit and 64-bit timestamp handling diverge; and the ownership/lazy-padding handshake is subtle but central to avoiding broken subbuffers.

## `sources/lttng-ust/src/common/ringbuffer/frontend_types.h`
- Defines the major frontend data structures for channels, hot/cold commit counters, crash-dump ABI headers, ring-buffer state, and per-reservation private context.
- `struct lttng_crash_abi` is especially tooling-relevant: it documents offsets/lengths/stride metadata for offline crash extraction. `struct lttng_ust_ring_buffer` combines live runtime counters with embedded crash ABI data.
- Also provides helpers for channel private data access, owner ID validation, `CHAN_WARN_ON`, and context alignment.
- Risks/study notes: these layouts are performance-sensitive and concurrency-sensitive; padding/alignment attributes are deliberate; and fields like `owner_id`, `record_disabled`, and `use_creation_timestamp` affect runtime semantics across many call sites.

## `sources/lttng-ust/src/common/ringbuffer/nohz.h`
- Small compile-time adapter for nohz/tick-related ring-buffer hooks.
- If `CONFIG_LIB_RING_BUFFER` is enabled, functions are declared; otherwise inline no-op stubs are provided.
- Integration role is allowing callers to invoke tick/nohz hooks unconditionally.
- Study note: this header shows optional kernel-style integration points, but no implementation is visible here.

## `sources/lttng-ust/src/common/ringbuffer/rb-init.h`
- Declares ring-buffer subsystem initialization helpers.
- Exposes hidden `lttng_ringbuffer_alloc_tls()` and `lttng_ust_ringbuffer_set_allow_blocking()`.
- Integration role is process/thread startup and behavior configuration for the ring-buffer runtime.
- Study note: implementation is not shown, so only the required initialization surface is visible.

## `sources/lttng-ust/src/common/ringbuffer/ring_buffer_backend.c`
- Implements backend/channel allocation, reset, and read-side access over the SHM-backed ring-buffer storage.
- Important functions are `lib_ring_buffer_backend_allocate()`, `lib_ring_buffer_backend_create()`, `channel_backend_init()`, reset helpers, and read/address accessors such as `lib_ring_buffer_read()`, `lib_ring_buffer_read_cstr()`, `lib_ring_buffer_offset_address()`, and backend-page lookup helpers.
- Integration role is translating channel geometry and populate policy into SHM objects and subbuffer/page tables. It uses `lttng_ust_map_populate_*()` to decide whether to prefault backing for per-CPU or shared buffers.
- Risks/study notes: geometry validation is strict (page-sized, power-of-two, at least two subbuffers), SHM alignment is carefully staged, and several helpers trust subbuffer/state invariants established by the frontend; `lib_ring_buffer_read_cstr()` deserves extra scrutiny because its visible copy/termination logic looks fragile.
