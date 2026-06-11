## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial ABI corpus XML for `liblttng-ust.so.0` on `elf-amd-x86_64`. It records ELF dependencies, exported function and variable symbols, C type layouts, and function signatures used for ABI comparison/regression checks.

**Dependencies:** The ELF `NEEDED` list includes `liblttng-ust-tracepoint.so.0`, `librt`, `libdl`, `liburcu-bp`, `liburcu-cds`, `libpthread`, `libc`, and the x86-64 dynamic loader. This ties the ABI snapshot to LTTng UST, Userspace RCU, glibc, pthreads, dynamic loading, and realtime APIs.

**Important exported symbols visible:**
- Safe/signal-oriented formatting and I/O helpers: `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `ust_safe_mbrtowc`, `patient_write`, `patient_send`.
- UST communication helpers: `ustcomm_connect_unix_sock`, `ustcomm_create_unix_sock`, `ustcomm_send_unix_sock`, `ustcomm_recv_unix_sock`, FD passing helpers, app command/reply helpers, channel/stream receive helpers, registration helpers.
- Lifecycle and synchronization: `lttng_ust_init`, `lttng_ust_exit`, `ust_lock`, `ust_unlock`, fork hooks `ust_before_fork`, `ust_after_fork_parent`, `ust_after_fork_child`.
- ABI/object handle management: `lttng_abi_create_root_handle`, `lttng_abi_map_channel`, `objd_ops`, `lttng_ust_objd_unref`, `lttng_ust_obj_get_name`, `lttng_ust_objd_table_owner_cleanup`.
- Probe/listing API: `lttng_probe_register`, `lttng_probe_unregister`, legacy aliases `ltt_probe_register`, `ltt_probe_unregister`, event/field list pruning and iteration helpers.
- Many internal-looking ring buffer, context, filter, session, transport, ELF, statedump, and tracepoint symbols are globally visible.

**Important variable symbols visible:**
- Tracepoint objects/providers such as `__tracepoint_lttng_ust_tracef___event`, `__tracepoint_lttng_ust_tracelog___TRACE_*`, `__tracepoint_provider_lttng_ust_*`.
- Runtime globals: `global_apps`, `local_apps`, `lttng_ust_loaded`, `ust_loglevel`, `lttng_get_cpu`, `lttng_trace_clock`, `lttng_static_ctx`.
- TLS symbol: `lib_ring_buffer_nesting`.
- Weak symbols include `lttng_ust_malloc_wrapper_init`, `lttng_ust_loaded`, and `__tracepoints__disable_destructors`.

**ABI/type configuration visible:**
- Snapshot is 64-bit C99 with GCC/glibc-derived type layouts.
- `LTTNG_UST_LFILE` wraps `struct __lttng_ust_sFILE`, a custom stdio-like structure used by bundled `snprintf` implementation files.
- Communication ABI includes `ustcomm_ust_msg` and `ustcomm_ust_reply`, both with large tagged unions carrying channel, stream, event, context, version, tracepoint, filter, and exclusion payloads.
- Public protocol structs include `lttng_ust_channel`, `lttng_ust_stream`, `lttng_ust_event`, `lttng_ust_context`, `lttng_ust_perf_counter_ctx`, `lttng_ust_tracepoint_iter`, and `lttng_ust_field_iter`.
- Event metadata types include `lttng_type`, `lttng_basic_type`, `lttng_integer_type`, `lttng_float_type`, `lttng_enum_desc`, `lttng_enum_entry`, and dynamic value/context types.
- Session/channel structures expose large hash tables using `cds_hlist_head[4096]`, making layout sensitive to Userspace RCU headers.

**Integration role:** This file is an ABI baseline for the x86_64 build of LTTng UST 2.10. It can be consumed by ABI checking tools to detect symbol, signature, enum, struct layout, variable size, TLS, and dependency drift between builds.

**Risks:**
- The ABI surface is broad and includes many internal-looking global symbols, so accidental changes to implementation details may become ABI breaks.
- Generated layout includes glibc/GCC header details such as `_IO_FILE`, `fpos_t`, `__va_list_tag`, `pthread_t`, and `sigset_t`; ABI comparisons may vary with compiler/libc versions.
- Several struct members appear as bitfield-like offsets such as `layout-offset-in-bits='31'` or `30`; reviewers should treat those as generated ABI data, not normal byte-aligned fields.
- Fixed padding arrays are common and ABI-relevant. Changing padding, enum values, union members, or array lengths can break protocol compatibility.
- This is only chunk 1 of 3 and ends inside `lttng-context-provider.c`, so later functions/types in that translation unit and subsequent ABI instructions are not visible here.

**Study notes:**
- Start from the top-level ELF symbol lists to understand exported ABI before drilling into individual `abi-instr` units.
- Treat `ust-comm.h` and `ust-abi.h` structs as protocol-critical because they describe messages exchanged with sessiond and object-handle commands.
- Pay special attention to exported weak symbols and TLS symbols; they often affect loader behavior and runtime interposition.
- For compatibility work, compare both symbol presence and concrete struct sizes/field offsets, not just function names.
