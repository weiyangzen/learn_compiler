## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial ABI XML dump for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`, covering exported/default-visible data types, variables, and functions from many `liblttng-ust` and `libringbuffer` compilation units. This chunk is ABI/binary-tooling source rather than handwritten implementation.

**Important symbols/configuration:**
- Context APIs: `lttng_context_*`, `lttng_add_*_to_ctx`, `lttng_ust_context_provider_{register,unregister}`, `lttng_ust_context_set_provider_rcu`, and global `lttng_static_ctx`.
- Event/session APIs: `lttng_session_{create,destroy,enable,disable,statedump,active}`, `lttng_channel_{enable,disable}`, `lttng_enabler_*`, `_lttng_get_sessions`, `synchronize_trace`.
- Filter ABI: `filter_op` enum has opcode values `0..100`, with bytecode validation/specialization/interpreter entry points: `lttng_filter_validate_bytecode`, `lttng_filter_specialize_bytecode`, `lttng_filter_interpret_bytecode`, `lttng_filter_false`.
- ELF/statedump support: `lttng_ust_elf_*` APIs expose build-id, debug-link, PIC, memory-size, create/destroy helpers; statedump exports tracepoint variables and `do_lttng_ust_statedump`, `lttng_ust_dl_update`, init/destroy functions.
- Trace helpers: `_lttng_ust_tracef` and many `_lttng_ust_tracelog_TRACE_*` variadic functions, plus tracepoint provider globals.
- Ring buffer/client ABI: visible structs include `lttng_ust_lib_ring_buffer_ctx`, `lttng_ust_lib_ring_buffer_config`, `lttng_ust_lib_ring_buffer_client_cb`, client callback globals for discard/overwrite/metadata variants, and init/exit functions for each client.
- Clock/getcpu/environment hooks: `lttng_ust_trace_clock_set_*_cb`, `lttng_ust_enable_trace_clock_override`, `lttng_ust_clock_init`, `lttng_ust_getcpu_override`, `lttng_ust_getcpu_init`, `lttng_getenv`, `lttng_ust_getenv_init`.
- Shared-memory/ring-buffer layout types are explicitly captured: `shm_object`, `shm_object_table`, `lttng_ust_shm_handle`, `shm_ref`, `channel_backend`, `lttng_crash_abi`, commit counters, backend subbuffer/count/page references.
- ABI-sensitive sizes and offsets are embedded, e.g. `lttng_ust_lib_ring_buffer_ctx` is `960` bits, `lttng_channel` is `960` bits, `lttng_session` is `525504` bits, and `lttng_crash_abi` is `992` bits.

**Dependencies visible in the chunk:**
- Header-originated ABI from `../include/lttng/ust-events.h`, `../include/lttng/ust-abi.h`, `../include/lttng/ringbuffer-config.h`, `../include/lttng/ust-elf.h`, tracef/tracelog headers, and `libringbuffer` headers.
- System type dependencies from glibc/Linux headers: `stdint-*`, `sys/types.h`, `asm-generic/int-ll64.h`, `timer_t`.
- Internal data structures depend heavily on Userspace RCU list/hash types such as `cds_list_head`, `cds_hlist_node`, and `cds_hlist_head`.

**Integration role:**
- This file is likely consumed by ABI comparison tooling to ensure the exported ABI of `liblttng-ust.so.0` remains stable across builds/releases.
- The chunk maps source-level C declarations to ELF symbol IDs, making it useful for detecting incompatible changes in function signatures, struct layouts, enum values, exported globals, and callback-table contracts.
- Ring-buffer, context, filter, event/session, statedump, and clock subsystems all meet here as a single binary interface surface.

**Risks:**
- Struct layout changes are high risk: many structs include explicit offsets, flexible arrays, padding, bitfields, anonymous unions, and shared-memory references.
- Enum value drift is ABI-breaking for binary protocols, especially `filter_op`, ring-buffer mode/output/backend enums, and enabler types.
- Callback table changes in `lttng_ust_lib_ring_buffer_client_cb`, `lttng_ust_client_lib_ring_buffer_client_cb`, or `lttng_trace_clock` can break out-of-tree users compiled against previous layouts.
- Variadic trace/log functions expose stable call signatures but are hard to validate mechanically beyond ABI shape.
- Some layout offsets shown as small values such as `31`, `30`, etc. appear to represent bitfield positions; ABI tooling consumers must interpret these correctly.

**Study notes:**
- Read this as an ABI contract, not implementation logic.
- Track symbol names, return types, parameter types, struct sizes, member offsets, enum numeric values, and exported globals.
- Pay special attention to duplicated type declarations across compilation units; identical C types may receive different `type-id-*` values in the XML.
- For ring-buffer and shared-memory work, focus on `lttng_crash_abi`, `shm_ref`, `lttng_ust_shm_handle`, `channel_backend`, and client callback structs because they encode cross-process/shared-memory assumptions.
