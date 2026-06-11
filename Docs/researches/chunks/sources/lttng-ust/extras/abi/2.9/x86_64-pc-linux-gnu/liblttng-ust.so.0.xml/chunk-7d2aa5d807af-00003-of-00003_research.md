## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial ABI corpus XML for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`. This chunk records exported variables, enums, struct layout fragments, pointer typedefs, and function signatures for ring buffer frontend, shared-memory handling, and CPU-count support.

**Important symbols/configuration:**
- `lttng_ust_lib_ring_buffer_ctx` layout tail is visible, including offsets for `pre_offset`, `tsc`, `rflags`, `ctx_len`, `ip`, `priv2`, `padding2`, and `backend_pages`.
- `enum switch_mode` exposes `SWITCH_ACTIVE = 0` and `SWITCH_FLUSH = 1`.
- Exported globals include `lttng_crash_magic_xor`, `lib_ring_buffer_nesting`, and `__num_possible_cpus`.
- Ring buffer frontend API includes channel lifecycle, stream FD management, read/open/release, snapshot, consumer movement, subbuffer get/put, slow reserve/switch/deliver paths, and TLS/signal initialization.
- Shared-memory API includes object table creation/allocation/append/destruction plus `zalloc_shm` and `align_shm`.
- CPU support includes `_get_num_possible_cpus()`.

**Dependencies and referenced types:**
- Heavily depends on ring buffer types: `lttng_ust_lib_ring_buffer`, `lttng_ust_lib_ring_buffer_config`, `channel`, `channel_backend`, and `lttng_ust_lib_ring_buffer_backend_pages`.
- Shared memory integration uses `lttng_ust_shm_handle`, `shm_object`, `shm_object_table`, `shm_ref`, and `shm_object_type`.
- ABI-relevant scalar types include `size_t`, `uint32_t`, `uint64_t`, `unsigned long int`, pointers, and file descriptors represented as `int`.

**Integration role:**
- This XML is ABI metadata rather than executable source. It likely supports ABI comparison, compatibility tracking, or binary interface validation for LTTng-UST 2.9.
- The visible exported functions form the lower-level ring buffer and shared-memory interface used by tracing channels and consumers.
- The `channel_create` / `channel_destroy` / `channel_get_ring_buffer` path connects channel setup to per-stream ring buffers and shared-memory mappings.

**Risks:**
- Struct member offsets and exported signatures are ABI-sensitive; changing field order, size, alignment, enum values, return types, or parameter types would affect compatibility.
- Functions expose low-level ownership-sensitive resources: shared-memory mappings, wakeup/wait FDs, stream FDs, and consumer state.
- The slow-path ring buffer functions suggest concurrency-sensitive code paths around reservation, delivery, flushing, and timestamp handling.
- Globals such as `lib_ring_buffer_nesting` and `__num_possible_cpus` are exported ABI state; changes to visibility or type would be observable.

**Study notes:**
- Treat this file as a generated ABI contract: source locations in `filepath`/`line` point back to implementation headers and C files.
- For compatibility review, prioritize `elf-symbol-id`, function signatures, enum values, and class/member layout offsets.
- The chunk is only the tail of the XML corpus, so earlier type definitions are referenced by `type-id-*` but not visible here.
