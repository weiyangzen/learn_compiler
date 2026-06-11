## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial ABI description for `liblttng-ust.so.0` on 64-bit x86_64 Linux. This chunk records exported C symbols, struct/union/enum layouts, typedefs, pointer types, and source locations across `liblttng-ust` and `libringbuffer`. It is ABI/binary-tooling data, likely intended for compatibility comparison.

**Important symbols/configuration:**
- Context APIs: `lttng_context_init/exit`, `lttng_append_context`, `lttng_context_add_rcu`, `lttng_remove_context_field`, `lttng_destroy_context`, `lttng_session_context_init`, app context provider registration, and built-in context add/reset/fixup APIs for `vtid`, `vpid`, `pthread_id`, `procname`, `ip`, `cpu_id`, and perf counters.
- Session/channel/enabler APIs: `_lttng_get_sessions`, `lttng_session_create/destroy/enable/disable/statedump/active`, `lttng_channel_enable/disable`, `lttng_enabler_create/enable/disable`, and attach APIs for context, bytecode, and exclusions.
- Filtering ABI: `filter_op` enum enumerates bytecode operations through `NR_FILTER_OPS = 74`; validator/specializer/interpreter exports include `lttng_filter_validate_bytecode`, `lttng_filter_specialize_bytecode`, `lttng_filter_interpret_bytecode`, `lttng_filter_false`, and bytecode runtime/free/link helpers.
- ELF/statedump APIs: `lttng_ust_elf_create/destroy`, `is_pic`, `get_memsz`, `get_build_id`, `get_debug_link`; statedump exports include `do_lttng_ust_statedump`, `lttng_ust_dl_update`, init/destroy, and tracepoint variables for load/unload/build-id/debug-link/start/end.
- Ring buffer/client ABI: transport registry functions, ring buffer client callback structs, client callback globals for metadata/discard/overwrite and RT variants, init/exit functions, backend creation/reset/free/read/address helpers.
- Override hooks: trace clock callbacks via `lttng_ust_trace_clock_set_*`, `lttng_ust_enable_trace_clock_override`, `lttng_ust_clock_init`; CPU override via `lttng_ust_getcpu_override` and `lttng_ust_getcpu_init`.
- Convenience tracing exports: `_lttng_ust_tracef` and many `_lttng_ust_tracelog_TRACE_*` variadic functions.

**Key layouts visible:**
- `lttng_ust_lib_ring_buffer_ctx`: 960 bits, carries channel, shm handle, sizes/alignment, CPU, buffer pointer, offsets, timestamp, flags, context length, IP, private data, and backend pages.
- `lttng_ctx`: 320 bits; field pointer, counts, largest alignment, padding.
- `lttng_ctx_field`: large callback-bearing context field with `get_size`, `record`, `get_value`, optional perf counter union, destroy callback, and field name.
- `lttng_channel`, `lttng_session`, `lttng_event`, `lttng_enabler`: core tracing object layouts, with list/hash nodes, context pointers, enabled/state flags, event parameters, bytecode/exclusion lists, and session ownership/statedump state.
- Shared-memory/ring-buffer types: `lttng_ust_shm_handle`, `shm_object_table`, `shm_object`, `shm_ref`, `channel_backend`, `lttng_ust_lib_ring_buffer_backend`, `commit_counters_hot/cold`, `lttng_crash_abi`.
- `lttng_ust_lib_ring_buffer_config`: mode/config enums for allocation, sync, overwrite/discard, output, backend, oops consistency, IPI barrier, wakeup mode, clock bits, callback table, client type, and padding.
- ELF helper structs normalize ELF header/section metadata into fixed-width fields independent of native ELF structs.

**Dependencies:**
- LTTng UST headers: `ust-events.h`, `ust-abi.h`, `ust-elf.h`, `ringbuffer-config.h`, tracepoint provider headers.
- Ring buffer internals: `shm_types.h`, `shm_internal.h`, `backend_types.h`, `frontend_types.h`, `vatomic.h`, `getcpu.h`.
- Userspace RCU-style list/hash types appear as `cds_list_head`, `cds_hlist_node`, and hash table members.
- Linux/perf ABI dependencies are visible through `perf_event_attr`, `__u32`, `__u64`, `__s32`.
- Standard system typedefs appear for `size_t`, `ssize_t`, `off_t`, `timer_t`, fixed-width integer types.

**Integration role:**
- This XML chunk ties exported library symbols back to source files and exact C type layouts, making it central to ABI regression checks.
- The visible APIs form the runtime spine of LTTng UST: contexts attach metadata to events, sessions/channels/enablers control tracing, filters decide event acceptance, ring buffers store event data, statedump/ELF helpers describe loaded binaries, and clock/getcpu overrides let applications customize platform-specific behavior.

**Risks and compatibility notes:**
- Many structs expose concrete sizes, offsets, padding, function pointer signatures, and global variables; changing any field order, enum value, callback signature, or exported symbol can be ABI-visible.
- Flexible arrays such as `objects[]`, `data[]`, names arrays, and ring-buffer arrays require careful size/allocation handling in source code.
- Variadic exports like `_lttng_ust_tracef` and `_lttng_ust_tracelog_TRACE_*` are ABI-sensitive despite weak type checking at call sites.
- Several bitfield-like offsets are shown as small offsets such as `31`, `30`, etc.; these should be treated as ABI-tool representation details and reviewed carefully before comparing manually.
- Repeated struct declarations with different `type-id`s occur per compilation unit; equivalence should be based on names/layouts and referenced declarations, not raw type-id reuse.

**Study notes:**
- Read this file as generated ABI metadata, not as implementation logic.
- The highest-value map is: context/session/event APIs in `liblttng-ust`, filter bytecode pipeline, ELF/statedump helpers, then `libringbuffer` backend/frontend storage APIs.
- When studying ABI stability, focus first on exported `function-decl` and `var-decl` entries with `elf-symbol-id`, then on the layouts of structs they expose through parameters, globals, and callback tables.
