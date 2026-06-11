## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.2.xml`

This is a libabigail-style ABI corpus for `liblttng-ust-ctl.so.2`, not hand-written implementation code. The visible chunk captures the x86_64 ELF ABI surface for `ustctl.c` with `address-size='64'`, `LANG_C99`, and `soname='liblttng-ust-ctl.so.2'`.

Purpose: document/check the binary ABI of LTTng UST control library version 2.9 on `x86_64-pc-linux-gnu`. It records exported ELF symbols, dependent shared libraries, public data layout, typedefs, enums, structs/unions, pointer types, and visible function prototypes.

Important configuration and dependencies:
- ELF architecture: `elf-amd-x86_64`.
- Runtime dependencies: `librt.so.1`, `libdl.so.2`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, `ld-linux-x86-64.so.2`.
- ABI instruction source: `path='ustctl.c'`, `comp-dir-path='liblttng-ust-ctl'`.
- External type sources include LTTng headers such as `../include/lttng/ust-ctl.h`, `../include/lttng/ust-abi.h`, `../include/lttng/ust-events.h`, ring buffer headers, and URCU headers.

Important exported symbols:
- Control API: `ustctl_create_session`, `ustctl_start_session`, `ustctl_stop_session`, `ustctl_create_channel`, `ustctl_create_event`, `ustctl_create_stream`, `ustctl_destroy_channel`, `ustctl_destroy_stream`, `ustctl_enable`, `ustctl_disable`.
- Consumer/ring-buffer access: `ustctl_get_next_subbuf`, `ustctl_put_next_subbuf`, `ustctl_get_subbuf`, `ustctl_put_subbuf`, `ustctl_snapshot`, `ustctl_flush_buffer`, `ustctl_get_mmap_base`, `ustctl_get_mmap_len`, `ustctl_get_packet_size`, `ustctl_get_content_size`, timestamp and sequence getters.
- Registration/notification protocol: `ustctl_recv_reg_msg`, `ustctl_recv_notify`, `ustctl_recv_register_event`, `ustctl_reply_register_event`, `ustctl_recv_register_enum`, `ustctl_reply_register_enum`, `ustctl_recv_register_channel`, `ustctl_reply_register_channel`.
- Transport and socket helpers: many `ustcomm_*` functions for Unix sockets, FD passing, app/sessiond communication, and timeout setup.
- Ring buffer internals are also globally exported: `channel_create`, `channel_destroy`, `lib_ring_buffer_*`, `shm_object_table_*`, `lttng_transport_*`.
- Global variables include `ust_loglevel`, `__num_possible_cpus`, `lib_ring_buffer_nesting` TLS, `lttng_trace_clock`, `lttng_get_cpu`, callback pointers, and crash ABI data.

Important ABI types visible:
- `ustctl_consumer_channel` wraps an `lttng_channel*`, `ustctl_consumer_channel_attr`, and wait/wakeup FDs.
- `ustctl_consumer_stream` holds shared-memory handle, ring buffer pointer, parent channel, `shm_fd`, wait/wakeup FDs, CPU, and memory-map size.
- `ustctl_consumer_channel_attr` carries channel type, subbuffer sizing, overwrite mode, timer intervals, output mode, channel id, and UUID.
- `lttng_ust_object_data`, `lttng_ust_event`, `lttng_ust_filter_bytecode`, `lttng_ust_event_exclusion`, and context/event iterator structs define sessiond/UST ABI payloads.
- Ring buffer ABI is heavily represented through `channel`, `channel_backend`, `lttng_ust_lib_ring_buffer`, `lttng_ust_lib_ring_buffer_config`, callback tables, shared-memory refs, crash ABI layout, commit counters, and backend page/subbuffer structs.
- Metadata/type-description ABI includes `ustctl_field`, `ustctl_type`, `ustctl_basic_type`, `ustctl_enum_entry`, plus LTTng event-side equivalents.

Integration role: this file is likely used as a reference ABI snapshot for compatibility checking. It ties the control API to session daemon communication, UST object lifecycle, shared-memory ring buffers, metadata writing, event/enum/channel registration, and consumer-side stream reading.

Risks and cautions:
- This chunk is partial and ends mid-declaration, so later functions/types are unavailable here.
- The ABI is architecture-sensitive: `size_t`, pointers, `unsigned long`, alignment, and struct sizes are x86_64-specific.
- Many internal-looking symbols are globally visible; changing visibility or layout could be an ABI break.
- Struct padding and flexible arrays are part of the recorded ABI. Manual edits to this XML would be risky unless intentionally updating a generated baseline.
- Some layouts use unusual bit offsets consistent with bitfields or ABI-tool representation; compare with libabigail tooling rather than eyeballing only.

Study notes: focus first on the `ustctl_*` public functions and their carrier structs, then trace how those depend on ring-buffer/shared-memory structures. For ABI review, compare this file against another corpus with `abidiff` rather than source diff alone.
