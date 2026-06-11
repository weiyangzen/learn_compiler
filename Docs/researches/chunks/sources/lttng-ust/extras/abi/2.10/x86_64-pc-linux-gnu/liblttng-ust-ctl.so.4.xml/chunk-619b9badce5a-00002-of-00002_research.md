## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`

This chunk is the tail of an ABI corpus for `liblttng-ust-ctl.so.4`, targeting 64-bit `x86_64-pc-linux-gnu`. It records exported C ABI surface, type layouts, function signatures, global variables, source locations, ELF symbol IDs, and compilation-unit origins. The file is ABI/binary-tooling input, not hand-written runtime logic.

Important ABI areas visible:

- `liblttng-ust-ctl/ustctl.c`: control-plane API for sessions, channels, streams, metadata, filters, exclusions, tracepoint lists, calibration, quiescence, object duplication/release, and communication with UST/sessiond.
- `liblttng-ust-comm/lttng-ust-comm.c`: Unix socket helpers, FD passing, app command/reply protocol, channel/stream receive, registration messages, event/enum/channel registration, socket timeouts, and `lttng_ust_strerror`.
- `lttng-ust-fd-tracker.c`: FD tracker lifecycle, lock/unlock, add/delete, safe close/fclose/closefrom callbacks.
- `liblttng-ust/ust-core.c`: transport registry, enum lookup, dummy context callbacks, app-context detection.
- `getenv.c`, `lttng-clock.c`, `lttng-getcpu.c`: exported initialization/override hooks for environment access, trace clock callbacks, and CPU lookup.
- Ring buffer clients: discard/overwrite/metadata variants expose callback pointer globals plus init/exit functions.
- `libringbuffer`: backend/frontend/shared-memory APIs for channel creation, stream handles, buffer reset/read/snapshot/sub-buffer operations, delivery slow paths, shared memory object tables, and CPU count initialization.
- `snprintf`: bundled signal-safe formatting support exposes `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `__sfvwrite`, `__swsetup`, `ust_safe_mbrtowc`, `patient_write`, and `patient_send`.

Key ABI data structures include `ustcomm_ust_msg`, `ustcomm_ust_reply`, `lttng_ust_channel`, `lttng_ust_stream`, `lttng_ust_context`, `lttng_transport`, `lttng_enum`, ring-buffer callback structs, trace-clock callback tables, custom `LTTNG_UST_LFILE`, `__lttng_ust_suio`, and embedded glibc types such as `_IO_FILE`, `fpos_t`, `mbstate_t`, and `__va_list_tag`.

Dependencies visible in the ABI are LTTng UST internal headers, Unix sockets and file descriptors, shared memory/ring-buffer primitives, C99, glibc stdio/locale/varargs types, and architecture-specific pointer/integer layout assumptions. Many APIs pass opaque internal pointers such as `lttng_ust_shm_handle*`, `channel*`, `lttng_ust_lib_ring_buffer*`, and `lttng_ust_object_data*`.

Integration role: this XML is suitable as an ABI baseline for detecting incompatible changes to exported symbols, function signatures, structure sizes, field offsets, enum values, and global variables. It bridges source-level declarations back to binary symbols through `elf-symbol-id`, `visibility='default'`, and source `filepath`/`line` metadata.

Risks and study notes:

- The chunk starts mid-`ustctl.c`; earlier type definitions and symbols are unavailable here.
- Struct sizes and offsets are ABI-sensitive; changing padding, unions, callback pointer order, or integer widths would affect consumers.
- Several globals are exported, including callback pointer globals and state variables like `lttng_trace_clock`, `lttng_get_cpu`, `lib_ring_buffer_nesting`, `__num_possible_cpus`, and `ust_loglevel`.
- Embedded libc layout types make the ABI snapshot sensitive to toolchain/libc version and target architecture.
- FD-passing, shared-memory, and ring-buffer APIs have high integration risk because they combine kernel objects, memory-map sizes, callback tables, and cross-process protocol structs.
