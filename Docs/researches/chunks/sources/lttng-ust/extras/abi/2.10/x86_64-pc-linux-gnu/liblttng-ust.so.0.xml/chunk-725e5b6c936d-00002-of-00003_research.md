## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose**  
This chunk is a generated ABI description for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`, not hand-written implementation code. It records exported symbols, type layouts, enum values, pointer/function signatures, source file origins, and ELF symbol identities. In this slice, the ABI surface covers context handling, sessions/channels/enablers, filter bytecode, ELF/statedump support, trace helpers, ring-buffer clients/backend, clock/getcpu overrides, and utility helpers.

**Important symbols and configuration visible here**  
The context subsystem is heavily represented: `lttng_context_*`, `lttng_add_*_to_ctx` for built-in fields (`vtid`, `vpid`, `pthread_id`, `procname`, `ip`, `cpu_id`, perf counters), plus provider registration APIs such as `lttng_ust_context_provider_register`, `lttng_ust_context_provider_unregister`, and `lttng_ust_context_set_provider_rcu`. The core data carriers are `lttng_ctx`, `lttng_ctx_field`, `lttng_channel`, `lttng_session`, and `lttng_ust_lib_ring_buffer_ctx`; the latter’s exact field order and offsets are ABI-relevant because callbacks record into it directly.

The session/event control plane is exposed through `lttng_session_create/destroy/enable/disable/statedump`, `lttng_channel_enable/disable`, `lttng_enabler_create/enable/disable`, and attach helpers for bytecode, exclusions, and contexts. Filter support is explicit: `lttng_filter_validate_bytecode`, `lttng_filter_specialize_bytecode`, `lttng_filter_interpret_bytecode`, `lttng_filter_false`, `lttng_enabler_event_link_bytecode`, and cleanup helpers. The `filter_op` enum is a key configuration artifact because it fixes the bytecode instruction set, including arithmetic, comparisons, string ops, casts, context access, and star-glob operations.

Ring-buffer configuration is visible through `lttng_ust_lib_ring_buffer_config` and its enums: allocation mode, sync mode, overwrite/discard mode, output type, backend type, oops consistency, IPI behavior, and wakeup strategy. Callback vtables such as `lttng_ust_lib_ring_buffer_client_cb` and `lttng_ust_client_lib_ring_buffer_client_cb`, plus exported client tables like `lttng_client_callbacks_discard`, `...overwrite`, and `...metadata`, show that the transport/backend layer is selected through structured callback sets rather than a single monolithic implementation.

**Dependencies and integration role**  
This XML ties exported ABI back to headers like `include/lttng/ust-events.h`, `include/lttng/ust-abi.h`, `include/lttng/ringbuffer-config.h`, `include/lttng/ust-elf.h`, and `libringbuffer/*`. The integration story visible in this chunk is:

- Context fields are appended to `lttng_ctx`, attached to sessions/channels/enablers, and recorded through `lttng_ust_lib_ring_buffer_ctx`.
- Enablers attach filter bytecode, exclusions, and contexts, then participate in event activation.
- Filter bytecode flows through validate -> specialize -> interpret/link runtime stages.
- ELF parsing (`lttng_ust_elf_*`) and statedump (`lttng_ust_statedump_*`, `lttng_ust_dl_update`) support binary/module metadata emission.
- Ring-buffer backends expose initialization, memory layout, and read/address helpers (`channel_backend_init/free/reset`, `lib_ring_buffer_read*`, `lib_ring_buffer_*_address`).
- Utility-facing APIs include `tracef`, `tracelog`, star-glob helpers, environment access, dynamic-type lookup, trace-clock override, and CPU-ID override.

**Risks and study notes**  
The main risk surface here is ABI stability: struct sizes, field ordering, enum values, and callback signatures are all frozen by consumers of the shared library. `lttng_session`, `lttng_channel`, ring-buffer structs, shared-memory structs, and crash ABI structs are especially sensitive because their layouts are exported. This file is also architecture-specific, so widths/offsets here should not be generalized beyond `x86_64`. Because this is generated ABI metadata, it does not describe behavior, locking, ownership, or error semantics; it only proves the binary contract.

For study, use the `filepath` and `line` attributes as a map back to real implementation files. Repeated type declarations across `<abi-instr>` blocks are useful: they show which subsystems depend on the same layout. The most productive paths in this chunk are the context pipeline, the filter bytecode pipeline, and the ring-buffer callback/configuration interfaces, since they connect many exported symbols and most of the ABI-heavy structs.
