## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:**  
This chunk is the tail of an ABI corpus XML for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`. It records exported ABI-visible C declarations from LTTng-UST ring buffer implementation files, including structure layout, enum values, global variables, and function signatures. The file is likely used for ABI comparison/regression tooling rather than runtime execution.

**Important Symbols / Configuration:**  
Visible ABI instructions cover `libringbuffer` sources:

- `ring_buffer_backend.c`
  - `lib_ring_buffer_backend_reset`
  - `lib_ring_buffer_backend_create`

- `ring_buffer_frontend.c`
  - `struct lttng_ust_lib_ring_buffer_ctx`, size `960` bits / `120` bytes.
  - Public fields include `chan`, `priv`, `handle`, `data_size`, `largest_align`, `cpu`, `buf`, `slot_size`, offsets, `tsc`, flags, context length, `ip`, `priv2`, padding, and `backend_pages`.
  - `enum switch_mode`:
    - `SWITCH_ACTIVE = 0`
    - `SWITCH_FLUSH = 1`
  - Globals:
    - `uint8_t lttng_crash_magic_xor[16]`
    - `unsigned int lib_ring_buffer_nesting`
  - Ring-buffer lifecycle/control functions:
    - `channel_create`, `channel_destroy`, `channel_reset`
    - `lib_ring_buffer_create`, `lib_ring_buffer_reset`
    - `lib_ring_buffer_open_read`, `lib_ring_buffer_release_read`
    - `lib_ring_buffer_get_subbuf`, `lib_ring_buffer_put_subbuf`
    - `lib_ring_buffer_snapshot`, `lib_ring_buffer_snapshot_sample_positions`
    - `lib_ring_buffer_move_consumer`
    - `lib_ring_buffer_reserve_slow`
    - `lib_ring_buffer_switch_slow`
    - `lib_ring_buffer_check_deliver_slow`
  - Channel/stream fd helpers:
    - `channel_handle_create`
    - `channel_handle_add_stream`
    - `channel_handle_get_nr_streams`
    - `channel_get_ring_buffer`
    - `ring_buffer_channel_close_wait_fd`
    - `ring_buffer_channel_close_wakeup_fd`
    - `ring_buffer_stream_close_wait_fd`
    - `ring_buffer_stream_close_wakeup_fd`
  - Initialization/fixup:
    - `lttng_ust_ringbuffer_set_allow_blocking`
    - `lttng_fixup_ringbuffer_tls`
    - `lib_ringbuffer_signal_init`

- `shm.c`
  - Shared-memory object/table management:
    - `shm_object_table_create`
    - `shm_object_table_alloc`
    - `shm_object_table_append_shm`
    - `shm_object_table_append_mem`
    - `shm_object_table_destroy`
    - `zalloc_shm`
    - `align_shm`

- `smp.c`
  - Global:
    - `int __num_possible_cpus`
  - Function:
    - `_get_num_possible_cpus`

**Dependencies / ABI Types:**  
The declarations depend heavily on previously defined ABI type IDs not fully visible in this chunk, including `lttng_ust_lib_ring_buffer`, `channel`, `channel_backend`, `lttng_ust_shm_handle`, `shm_object`, `shm_object_table`, `shm_ref`, `lttng_ust_lib_ring_buffer_config`, `size_t`, `uint32_t`, `uint64_t`, and `int64_t`.

**Integration Role:**  
This section describes the public/global ABI surface for LTTng-UST’s shared-memory-backed ring buffer subsystem. The frontend APIs coordinate channel creation, stream registration, buffer reads/snapshots, sub-buffer switching, delivery checks, and consumer movement. The backend and `shm.c` APIs provide lower-level buffer/shared-memory setup. The `smp.c` symbols expose CPU-count initialization used by per-CPU stream/channel logic.

**Risks:**  
- ABI compatibility is sensitive to the exact size and layout of `lttng_ust_lib_ring_buffer_ctx`; offsets and field ordering are explicitly captured.
- Several internal-looking functions are exported with default visibility, so changing signatures, visibility, enum values, or global variable types could be ABI-breaking.
- File descriptor and shared-memory APIs expose ownership/lifecycle risks: mismatched create/destroy or close operations could cause leaks or invalid mappings.
- Slow-path ring-buffer functions accept raw pointers and offsets, so ABI consumers must match the exact expected data model.

**Study Notes:**  
Use this chunk as an ABI map, not as behavioral source. The most important study target is the interaction between `channel_create`, `channel_handle_create/add_stream`, `lib_ring_buffer_create`, and the shared-memory object table functions. For ABI review, prioritize changes to exported symbols, `switch_mode` enum values, and `lttng_ust_lib_ring_buffer_ctx` layout.
