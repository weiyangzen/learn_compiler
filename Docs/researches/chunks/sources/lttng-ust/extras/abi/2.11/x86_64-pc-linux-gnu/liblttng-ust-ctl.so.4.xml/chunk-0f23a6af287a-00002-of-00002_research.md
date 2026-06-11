## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`

**Purpose:** Partial ABI corpus for `liblttng-ust-ctl.so.4` on `x86_64-pc-linux-gnu`. This chunk records exported C ABI symbols, type layouts, struct/union sizes, enum values, globals, and function signatures across LTTng UST control, communication, ring-buffer, shared-memory, clock/getcpu, and signal-safe snprintf support code.

**Important symbols/configuration:**
- `ustctl_*` exports in `liblttng-ust-ctl/ustctl.c` cover session lifecycle, channel/event/context creation, enable/disable, filters/exclusions, tracepoint listing, metadata writes, object duplication/release, and channel/stream transfer between session daemon, consumer, and UST.
- `ustcomm_ust_msg` and `ustcomm_ust_reply` are protocol structs with fixed padding and tagged anonymous unions. Their layouts are ABI-critical: `ustcomm_ust_msg` is 4896 bits, `ustcomm_ust_reply` is 2592 bits.
- Socket/IPC helpers include `ustcomm_connect_unix_sock`, `ustcomm_send_unix_sock`, `ustcomm_recv_unix_sock`, FD passing helpers, app command send/reply functions, and registration helpers for events, enums, and channels.
- FD tracker exports include init/fixup/lock/unlock plus safe close APIs: `lttng_ust_safe_close_fd`, `lttng_ust_safe_fclose_stream`, and `lttng_ust_safe_closefrom_fd`.
- Core UST exports include transport lookup/register/unregister, enum lookup by descriptor, dummy context callbacks, and app-context name detection.
- Dynamic type support exposes `dt_var_fields[12]`, `lttng_ust_dynamic_type_field`, `lttng_ust_dynamic_type_choices`, and `lttng_ust_dynamic_type_tag_field`.
- Ring-buffer client variants expose callback globals and init/exit functions for metadata, discard, discard-rt, overwrite, and overwrite-rt clients.
- Clock/getcpu override points expose global callback state: `lttng_trace_clock`, `lttng_get_cpu`, and setters such as `lttng_ust_trace_clock_set_read64_cb` and `lttng_ust_getcpu_override`.
- Ring-buffer backend/frontend exports cover channel creation/destruction, shared-memory handle creation, stream attachment, read/open/snapshot/subbuffer operations, slow-path reserve/switch/deliver operations, and TLS/signal initialization.
- Shared-memory exports include object table creation/allocation/append/destruction plus `zalloc_shm` and `align_shm`.
- Signal-safe formatting support exports `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `__sflush`, `__sfvwrite`, `__swsetup`, `ust_safe_mbrtowc`, `patient_write`, and `patient_send`.

**Dependencies and ABI surface:**
- The XML depends on LTTng headers such as `ust-comm.h`, `lttng/ust-abi.h`, `lttng/ust-events.h`, ring-buffer headers, and local snprintf headers.
- It embeds glibc/system ABI types including `_IO_FILE`, `FILE`, `fpos_t`, `mbstate_t`, `__va_list_tag`, and integer typedefs.
- Many signatures use raw Unix descriptors, shared-memory handles, callback function pointers, `size_t`, `uint32_t`, `uint64_t`, and flexible/variable-size protocol data.
- `address-size='64'` and the `x86_64-pc-linux-gnu` path make this corpus architecture and libc-layout specific.

**Integration role:**
- This file is a binary ABI reference, likely used to compare exported symbol and type compatibility for LTTng UST 2.11.
- It ties high-level UST control APIs to lower-level Unix socket IPC, FD transfer, ring-buffer shared memory, and metadata/event registration.
- The ring-buffer and shm symbols show that the control library ABI exposes implementation-relevant primitives, not only a narrow public facade.

**Risks:**
- Struct layout changes, padding changes, enum value changes, or callback signature changes would be ABI-breaking for consumers relying on this corpus.
- Protocol structs with anonymous unions and fixed padding are especially sensitive to compiler, architecture, and header drift.
- Publicly visible internal-looking symbols such as `__sflush`, `__sfvwrite`, `channel_create`, and ring-buffer slow paths increase the compatibility burden.
- FD and shm APIs carry ownership/lifetime risk: many functions pass raw `int` FDs, `void *`, and output pointers.
- Clock/getcpu globals and override callbacks require careful initialization ordering.
- Embedded glibc types make this ABI snapshot unsuitable as a portable description across libc versions or non-x86_64 targets.

**Study notes:**
- Read this as ABI metadata, not implementation logic: line numbers point back to source files, but behavior is only inferable from signatures and layouts shown here.
- Start with the protocol structs `ustcomm_ust_msg` / `ustcomm_ust_reply`, then trace how `ustctl_*` calls map to `ustcomm_*` socket helpers.
- For binary compatibility review, focus on exported symbol names, parameter/return types, global variables, struct sizes, member offsets, and enum values.
- For runtime architecture, the visible path is: UST control APIs create/register tracing objects, communicate over Unix sockets and FD passing, then connect consumers to shared-memory ring buffers.
