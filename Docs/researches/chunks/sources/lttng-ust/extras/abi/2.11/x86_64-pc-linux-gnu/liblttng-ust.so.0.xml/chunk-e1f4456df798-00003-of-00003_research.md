## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial tail of an ABI corpus XML for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`. This chunk records exported ELF-visible declarations from LTTng UST ring buffer implementation files, especially `libringbuffer/ring_buffer_backend.c`, `ring_buffer_frontend.c`, `shm.c`, and `smp.c`.

**Important symbols/configuration:**

- Backend ring buffer API:
  - `channel_backend_init/free/reset`
  - `lib_ring_buffer_backend_create/reset/read`
  - Uses `channel_backend*`, `lttng_ust_lib_ring_buffer_backend*`, `lttng_ust_shm_handle*`, `shm_object*`.
- Frontend ring buffer API:
  - Lifecycle: `channel_create`, `channel_destroy`, `channel_reset`, `lib_ring_buffer_create`, `lib_ring_buffer_reset`.
  - Reader/consumer flow: `lib_ring_buffer_open_read`, `release_read`, `snapshot`, `snapshot_sample_positions`, `move_consumer`, `get_subbuf`, `put_subbuf`.
  - Slow paths: `lib_ring_buffer_reserve_slow`, `lib_ring_buffer_switch_slow`, `lib_ring_buffer_check_deliver_slow`.
  - FD helpers: `ring_buffer_channel_close_wait_fd`, `ring_buffer_channel_close_wakeup_fd`, `ring_buffer_stream_close_wait_fd`, `ring_buffer_stream_close_wakeup_fd`.
  - TLS/signal setup: `lttng_fixup_ringbuffer_tls`, `lib_ringbuffer_signal_init`.
- Shared-memory API:
  - `shm_object_table_create`, `shm_object_table_alloc`, `append_shm`, `append_mem`, `destroy`.
  - Allocation helpers: `zalloc_shm`, `align_shm`.
- SMP API:
  - Global `__num_possible_cpus`.
  - `_get_num_possible_cpus`.
- Visible data declarations:
  - `lttng_crash_magic_xor`
  - `lib_ring_buffer_nesting`
- Struct layout captured:
  - `struct lttng_ust_lib_ring_buffer_ctx`, size `960` bits.
  - Important fields include `chan`, `priv`, `handle`, `data_size`, `largest_align`, `cpu`, `buf`, `slot_size`, offsets, `tsc`, `rflags`, `ctx_len`, `ip`, `priv2`, `padding2[4]`, and `backend_pages`.
- Enum:
  - `enum switch_mode` with `SWITCH_ACTIVE = 0`, `SWITCH_FLUSH = 1`.

**Dependencies:** This chunk depends heavily on type declarations defined elsewhere in the ABI corpus via `type-id-*` references. Visible external concepts include LTTng UST channels, ring buffers, shared-memory handles, shared-memory objects, stream file descriptors, CPU IDs, timestamp counters, and wait/wakeup FDs.

**Integration role:** The XML acts as ABI metadata for binary compatibility tooling. It maps exported symbols to C source locations, parameter/return types, struct layouts, enum values, ELF symbol IDs, visibility, binding, and target address size. This is useful for comparing ABI changes across LTTng UST versions.

**Risks:** Struct layout and exported function signatures are ABI-sensitive. Changes to `lttng_ust_lib_ring_buffer_ctx` field order, size, padding, pointer widths, enum values, or exported symbol signatures could break consumers or ABI comparison baselines. Many functions expose low-level synchronization, shared-memory, FD, and CPU-specific behavior, so incorrect ABI drift may show up as runtime tracing, mmap, or consumer/producer failures.

**Study notes:** Treat this as generated ABI evidence, not implementation logic. The chunk shows what is exported and layout-relevant, but not function bodies. Earlier type definitions are unavailable here, so referenced `type-id-*` meanings should only be resolved from other ABI corpus chunks, not inferred beyond comments shown in this fragment.
