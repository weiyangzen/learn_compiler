## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`

Partial ABI corpus for `liblttng-ust-ctl.so.4` on `x86_64-pc-linux-gnu`. This chunk records exported C ABI declarations, type layouts, struct sizes/offsets, globals, and symbol-to-source mappings for LTTng-UST control, communication, ring buffer, shared memory, clock/getcpu, and safe snprintf support code.

Purpose:
- Serves as machine-readable ABI documentation/comparison input, likely for ABI compliance checking.
- Captures public/global ELF symbols with C signatures and concrete 64-bit layout details.
- The chunk starts mid-file, so many `type-id-*` references point to declarations from the previous chunk.

Important symbols/configuration:
- `liblttng-ust-ctl/ustctl.c`: session/object/channel/stream control API, including `ustctl_create_session`, `ustctl_create_event`, `ustctl_add_context`, `ustctl_set_filter`, `ustctl_set_exclusion`, `ustctl_start_session`, `ustctl_stop_session`, tracepoint listing, metadata writes, channel/stream FD closing, and send/receive helpers between UST, consumer, and session daemon.
- `liblttng-ust-comm/lttng-ust-comm.c`: Unix socket transport and protocol helpers, including socket creation/connect/listen/accept/close, raw send/recv, FD passing, app command/reply handling, registration messages, event/enum/channel registration, and send/receive timeout setup.
- Protocol structs: `ustcomm_ust_msg` is 4896 bits and contains `handle`, `cmd`, padding, and a large command union. `ustcomm_ust_reply` is 2592 bits with `handle`, `cmd`, `ret_code`, `ret_val`, padding, and reply union.
- ABI payload structs include `lttng_ust_channel`, `lttng_ust_stream`, and `lttng_ust_context`, with explicit padding and anonymous unions for forward-compatible layout.
- FD tracker exports `lttng_ust_init_fd_tracker`, lock/unlock helpers, add/delete tracking, safe close/fclose, and closefrom-style cleanup callbacks.
- Core LTTng symbols include transport registration/find/unregister, enum lookup, dummy context callbacks, and app-context detection.
- Dynamic type support exports `dt_var_fields`, `lttng_ust_dynamic_type_field`, `lttng_ust_dynamic_type_choices`, and `lttng_ust_dynamic_type_tag_field`.
- Ring buffer client variants export callback globals and init/exit pairs for discard, discard-rt, overwrite, overwrite-rt, and metadata clients.
- Clock/getcpu overrides expose function-pointer based callback configuration through `lttng_ust_trace_clock_set_*_cb`, `lttng_ust_enable_trace_clock_override`, `lttng_ust_clock_init`, `lttng_ust_getcpu_override`, and `lttng_ust_getcpu_init`.
- Ring buffer backend/frontend exports channel creation/destruction/reset, buffer read/address helpers, subbuffer get/put/snapshot/move operations, slow-path reserve/switch/deliver functions, and crash/TLS globals like `lttng_crash_magic_xor` and `lib_ring_buffer_nesting`.
- Shared memory exports object table creation/allocation/append/destroy plus `zalloc_shm` and `align_shm`.
- Safe snprintf subsystem exports custom `LTTNG_UST_LFILE` layout and helpers such as `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `__sflush`, `__sfvwrite`, `__swsetup`, `ust_safe_mbrtowc`, `patient_write`, and `patient_send`.
- Logging setup includes `volatile ust_loglevel ust_loglevel` and `init_usterr`.

Dependencies:
- LTTng internal headers visible in paths: `ust-comm.h`, `lttng/ust-abi.h`, `lttng/ust-events.h`, ring buffer headers, `clock.h`, `getcpu.h`, `frontend_types.h`, `frontend_internal.h`, and snprintf support headers.
- System ABI dependencies include glibc `FILE`, `_IO_FILE`, `fpos_t`, `mbstate_t`, and GCC/x86_64 `__va_list_tag`.
- Heavy use of Unix sockets, file descriptors, shared memory handles, callback function pointers, fixed-width integer types, and C99 ABI layout.

Integration role:
- This XML ties the control library to the UST session daemon, consumer daemon, application-side tracer protocol, ring buffer storage, and metadata/event registration paths.
- The socket/FD-passing functions are the bridge between process control messages and shared-memory ring buffer resources.
- Ring buffer backend/frontend and shared-memory declarations form the binary contract for trace data transport.
- Clock and CPU override hooks provide runtime customization points used by tracing infrastructure.
- Safe snprintf/patient write code appears integrated to support async/signal-conscious formatting and diagnostics.

Risks:
- Struct size, member offset, enum value, function signature, or global symbol changes are ABI-sensitive.
- Anonymous unions and padding fields are part of the captured layout; removing or resizing them would alter ABI even if source-level use seems unchanged.
- FD passing and shared-memory APIs are resource-lifetime sensitive; mismatched ownership can leak or close wrong descriptors.
- Variadic and `va_list` functions depend on x86_64 ABI details captured by `__va_list_tag`.
- Callback table layouts, especially ring buffer client callbacks and trace clock hooks, are fragile because callers depend on exact function-pointer ordering and types.
- This chunk is incomplete alone because many referenced `type-id`s are defined earlier in the XML.

Study notes:
- Read this file as ABI evidence, not implementation logic.
- Start with exported `function-decl` and `var-decl` entries; those are the externally visible contract.
- For compatibility work, compare symbol names, parameter types, return types, struct sizes, and `layout-offset-in-bits`.
- Pay special attention to protocol structs in `ust-comm.h` and `ust-abi.h`, because they encode cross-process message formats.
- Treat generated/system type declarations as ABI context; avoid over-focusing on glibc internals unless a public symbol exposes them.
