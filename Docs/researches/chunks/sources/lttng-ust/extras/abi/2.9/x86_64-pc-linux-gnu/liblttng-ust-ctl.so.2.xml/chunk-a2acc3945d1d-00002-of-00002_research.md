## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.2.xml`

This chunk is the tail of an ABI XML corpus for `liblttng-ust-ctl.so.2` on `x86_64-pc-linux-gnu`. It records exported C ABI symbols, type layouts, struct/union sizes, field offsets, function signatures, and source file provenance. It is binary-tooling-relevant rather than implementation source.

Important exported areas:

- `liblttng-ust-ctl/ustctl.c`: control-plane API for UST sessions, objects, channels, streams, tracepoint listing, filters, exclusions, calibration, quiescence, and data transfer between session daemon, consumer, and UST app.
  - Key symbols include `ustctl_create_session`, `ustctl_create_event`, `ustctl_add_context`, `ustctl_set_filter`, `ustctl_set_exclusion`, `ustctl_enable`, `ustctl_disable`, `ustctl_start_session`, `ustctl_stop_session`, `ustctl_tracepoint_list*`, `ustctl_recv_*_from_consumer`, `ustctl_send_*_to_ust`, `ustctl_create_channel`, and `ustctl_destroy_channel`.

- `liblttng-ust-comm/lttng-ust-comm.c`: Unix socket and session-daemon communication ABI.
  - Defines wire-message layouts `ustcomm_ust_msg` and `ustcomm_ust_reply`.
  - Exports socket helpers like `ustcomm_connect_unix_sock`, `ustcomm_create_unix_sock`, `ustcomm_send_unix_sock`, `ustcomm_recv_unix_sock`, FD-passing helpers, app command send/receive helpers, registration helpers for events/enums/channels, and timeout setters.

- `liblttng-ust-comm/lttng-ust-fd-tracker.c`: FD tracking and safe close helpers.
  - Exports tracker lifecycle/locking symbols and safe close wrappers: `lttng_ust_init_fd_tracker`, `lttng_ust_lock_fd_tracker`, `lttng_ust_add_fd_to_tracker`, `lttng_ust_safe_close_fd`, `lttng_ust_safe_fclose_stream`, `lttng_ust_safe_closefrom_fd`.

- `liblttng-ust` core pieces:
  - `ust-core.c`: transport registry, enum lookup, dummy context callbacks, app-context classifier.
  - `getenv.c`: `lttng_getenv`, `lttng_ust_getenv_init`.
  - `lttng-ust-dynamic-type.c`: dynamic type field table and choice lookup symbols.
  - Ring buffer clients: discard/overwrite/metadata and RT variants, each exposing callback pointer variables and init/exit functions.
  - `lttng-clock.c`: global `lttng_trace_clock` pointer plus callback override setters for read, frequency, UUID, name, and description.
  - `lttng-getcpu.c`: global `lttng_get_cpu` function pointer plus override/init symbols.

- `libringbuffer` ABI:
  - `ring_buffer_backend.c`: backend reset/create/init/free/read/address helpers.
  - `ring_buffer_frontend.c`: channel and buffer lifecycle, consumer movement, snapshots, subbuffer get/put, slow-path reserve/switch/delivery, stream FD close helpers, TLS/signal init.
  - `shm.c`: shared-memory object table allocation, append, destroy, alignment, and zero-allocation helpers.
  - `smp.c`: exported `__num_possible_cpus` and `_get_num_possible_cpus`.

- `snprintf` compatibility/safe formatting layer:
  - Defines local `LTTNG_UST_LFILE`, `__lttng_ust_sFILE`, `__lttng_ust_sbuf`, `__lttng_ust_siov`, `__lttng_ust_suio`.
  - Exports `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `__sflush`, `__sfvwrite`, `__swsetup`, `ust_safe_mbrtowc`, `patient_write`, `patient_send`, and `init_usterr`.

Key ABI/layout details visible:

- ABI address size is consistently `64`.
- Many public structs deliberately include padding arrays, e.g. `lttng_ust_channel`, `lttng_ust_stream`, `lttng_ust_context`, `ustcomm_ust_msg`, and `ustcomm_ust_reply`.
- `ustcomm_ust_msg` is `4896` bits and embeds a large command union.
- `ustcomm_ust_reply` is `2592` bits and embeds reply-specific union data.
- Ring-buffer callback struct `lttng_ust_client_lib_ring_buffer_client_cb` is `1216` bits and contains callback pointers for timestamps, discarded events, sizes, stream id, sequence number, and instance id.
- `lttng_trace_clock` is a callback table containing `read64`, `freq`, `uuid`, `name`, and `description`.
- Several exported global function-pointer variables form ABI hooks: `lttng_trace_clock`, `lttng_get_cpu`, and ring-buffer client callback pointers.

Dependencies and integration role:

- The ABI ties together UST control, app/sessiond communication, shared-memory ring buffers, Unix socket FD passing, trace clock overrides, CPU lookup overrides, and safe formatting utilities.
- It references public/internal headers under `../include/lttng`, `../include/ust-comm.h`, `libringbuffer/*`, `liblttng-ust/*`, and `snprintf/*`.
- Glibc/system ABI types appear directly in the corpus, including `FILE`, `_IO_FILE`, `fpos_t`, `mbstate_t`, `__va_list_tag`, `ssize_t`, and integer typedefs.

Risks and study notes:

- This file is ABI-sensitive: changes to exported symbol names, function signatures, struct sizes, field offsets, enum values, or padding affect compatibility.
- Socket and FD-passing APIs expose many raw `int` file descriptors; ownership and close semantics must be verified in implementation before modifying related code.
- Shared-memory and ring-buffer functions pass raw pointers, offsets, sizes, and handles; bounds, alignment, and lifetime rules are central risks.
- Callback-table globals are ABI hooks. Reordering fields or changing callback signatures would be a binary break.
- Variadic formatting symbols depend on platform `__va_list_tag` layout in this x86_64 corpus.
- Because this is only a partial ABI XML chunk, implementation behavior, error conventions, locking details, and ownership rules should not be inferred beyond the recorded signatures and layouts.
