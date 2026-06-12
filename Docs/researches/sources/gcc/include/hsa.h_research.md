# Research: sources/gcc/include/hsa.h

## Purpose

`sources/gcc/include/hsa.h` is the public C ABI for the HSA runtime interface bundled under GCC sources. It defines the fundamental handle types, status codes, memory-model operations, queue packet layouts, executable/code-object loading APIs, and ISA/agent discovery APIs that host-side tooling or runtimes use to interact with HSA-capable devices. The file is specification-heavy rather than implementation-heavy: most of its value lies in the contracts expressed by comments, enum values, struct layouts, and the ordering constraints between API calls.

## Important APIs and Data Structures

### Foundational ABI and platform macros

- `HSA_API`, `HSA_API_EXPORT`, `HSA_API_IMPORT`, `HSA_CALL`, and `HSA_EXPORT_DECORATOR` define symbol visibility and calling convention behavior.
- `HSA_LARGE_MODEL` and `HSA_LITTLE_ENDIAN` are compile-time ABI selectors that affect typedefs and struct field layout. The header emits a hard compile error if neither endianness macro path resolves.
- `HSA_DEPRECATED` is currently a placeholder macro, but the header still marks a large compatibility surface as deprecated in documentation and declarations.

### Status and common types

- `hsa_status_t` is the universal result code enum. It covers generic success/break states plus granular failure classes such as invalid handle kinds, incompatible arguments, frozen executable misuse, and out-of-resource conditions.
- `hsa_status_string` maps a status code to a descriptive string and is the main introspection API for turning numeric failures into user-facing diagnostics.
- `hsa_dim3_t`, `hsa_access_permission_t`, and `hsa_file_t` support grid sizing, ownership transfers, and code-object reader construction.

### Runtime lifecycle and discovery

- `hsa_init` / `hsa_shut_down` define the runtime reference-counted lifecycle. The header explicitly says nearly every other API is undefined before initialization and all handles become invalid after the last shutdown.
- System discovery relies on `hsa_system_get_info`, `hsa_extension_get_name`, `hsa_system_major_extension_supported`, and `hsa_system_get_major_extension_table`.
- Device discovery centers on `hsa_agent_t`, `hsa_iterate_agents`, `hsa_agent_get_info`, `hsa_agent_iterate_caches`, `hsa_agent_iterate_regions`, and `hsa_agent_iterate_isas`.
- Capability enums such as `hsa_system_info_t`, `hsa_agent_info_t`, `hsa_cache_info_t`, `hsa_region_info_t`, and `hsa_isa_info_t` define a large typed query surface. The comments document the expected C type for each query result, making buffer sizing and type matching part of the contract.

### Synchronization and queues

- `hsa_signal_t` and `hsa_signal_value_t` represent the main synchronization primitive. The header exposes a full family of atomic operations split by memory ordering suffixes (`_relaxed`, `_scacquire`, `_screlease`, `_scacq_screl`).
- `hsa_signal_wait_*` and `hsa_signal_group_wait_any_*` provide blocking/polling semantics with explicit warnings about spurious wakeups and the possibility that the returned value no longer satisfies the wake condition.
- `hsa_queue_t` is the host-visible queue descriptor. Important fields are `base_address`, `doorbell_signal`, `size`, `id`, and `type`.
- Queue index APIs (`hsa_queue_load_*`, `hsa_queue_store_*`, `hsa_queue_cas_*`, `hsa_queue_add_*`) expose producer/consumer coordination without exposing internal runtime implementation details.

### AQL packet definitions

- `hsa_kernel_dispatch_packet_t`, `hsa_agent_dispatch_packet_t`, `hsa_barrier_and_packet_t`, and `hsa_barrier_or_packet_t` define the binary packet formats written into queue rings.
- `hsa_packet_header_t`, `hsa_packet_header_width_t`, `hsa_kernel_dispatch_packet_setup_t`, and `hsa_kernel_dispatch_packet_setup_width_t` define bitfield offsets/widths used to construct packet headers portably.
- The `kernel_object`, `kernarg_address`, and `completion_signal` fields are the key integration points between executable loading, memory allocation, and dispatch submission.

### Memory and ISA surfaces

- `hsa_memory_allocate`, `hsa_memory_free`, `hsa_memory_copy`, `hsa_memory_assign_agent`, `hsa_memory_register`, and `hsa_memory_deregister` define the host allocation and ownership-transfer model for HSA-visible memory.
- `hsa_region_t` plus `hsa_region_segment_t` / `hsa_region_global_flag_t` distinguish fine-grained, coarse-grained, readonly, private, group, and kernarg memory regions.
- `hsa_isa_t`, `hsa_wavefront_t`, `hsa_isa_from_name`, `hsa_isa_get_info_alt`, `hsa_isa_get_exception_policies`, `hsa_isa_get_round_method`, `hsa_wavefront_get_info`, and iteration APIs expose static execution capability metadata.

### Executables, readers, symbols, and deprecated code objects

- `hsa_code_object_reader_t` reads vendor-specific code objects from file descriptors or memory buffers.
- `hsa_executable_t` is the main container for loaded code objects. The lifecycle is: create, optionally define external variables, load code objects, freeze, validate, query symbols, then destroy.
- `hsa_executable_load_program_code_object` and `hsa_executable_load_agent_code_object` separate program-wide metadata from agent-specific code.
- `hsa_executable_symbol_t` plus `hsa_executable_symbol_get_info` expose kernel object handles, kernarg sizes/alignment, group/private segment requirements, symbol addresses, linkage, and definition state.
- The file still carries the older `hsa_code_object_t` / `hsa_code_symbol_t` APIs as deprecated compatibility surface, signaling that consumers may still need to bridge legacy callers.

## Control Flow

The header implies a layered usage flow rather than implementing logic directly:

1. Process startup calls `hsa_init`.
2. The host queries system capabilities and available extensions with `hsa_system_get_info` and extension-support APIs.
3. The host enumerates agents, then queries each agent’s queues, caches, regions, and supported ISAs to choose a target device and memory strategy.
4. The host allocates/registers memory, including kernarg-capable memory if kernel dispatches will be submitted.
5. The host creates synchronization objects (`hsa_signal_create`) and one or more queues (`hsa_queue_create` or `hsa_soft_queue_create`).
6. The host creates an executable, loads program and/or agent code objects, defines unresolved external variables, freezes the executable, and optionally validates it.
7. The host resolves kernel or variable symbols from the frozen executable, extracts dispatch metadata, fills AQL packet structs in the queue ring, publishes write indices, and rings the queue doorbell signal.
8. Completion is observed through signal waits or signal-group waits, after which memory/queue/executable resources are destroyed and the runtime is shut down.

The comments also encode several local control-flow rules inside subsystems:

- Iterator APIs (`hsa_iterate_agents`, `hsa_agent_iterate_regions`, `hsa_agent_iterate_isas`, `hsa_executable_iterate_*`, etc.) stop early when the callback returns anything other than `HSA_STATUS_SUCCESS`.
- Many handles are only meaningful in a certain lifecycle phase. For example, executable symbol queries may return `0` handles or addresses before `hsa_executable_freeze`.
- Queue submission is split across packet writes, index publication, and doorbell signaling; the memory-order-specific helpers make that sequencing explicit.

## Dependencies

Direct source-level dependencies are minimal:

- Standard headers: `<stddef.h>`, `<stdint.h>`, and `<stdbool.h>` in C mode.
- C/C++ ABI compatibility through `extern "C"`.
- Compiler feature detection through `__GNUC__`, `__LP64__`, `_M_X64`, `__i386__`, and related platform macros.

Conceptual dependencies are stronger than textual ones:

- The API assumes an HSA runtime implementation behind the declarations.
- Many comments refer to vendor-specific code objects, extension tables, and the HSA Programming Reference Manual, so this header is only one layer of the full contract.
- AMD-specific extensions are embedded directly in enums (`HSA_AMD_SYSTEM_INFO_*`, `HSA_EXTENSION_AMD_*`), so the nominally generic ABI already carries vendor extension hooks.

## Integration Points

- Compiler/runtime integration: GCC-side components can include this header to compile against a stable HSA runtime ABI without depending on runtime source internals.
- Host-to-device dispatch: `hsa_executable_symbol_get_info(...KERNEL_OBJECT...)`, region allocation APIs, and `hsa_kernel_dispatch_packet_t` form the bridge from loaded executable metadata to queue submission.
- Device capability selection: agent, region, cache, and ISA query APIs provide the metadata a compiler driver, offload runtime, or loader would need to pick dispatch parameters and memory placement.
- Extension integration: major-version extension checks plus extension table retrieval let clients bind optional functionality without changing the core ABI.
- Legacy compatibility: deprecated code-object and symbol APIs provide an adaptation layer for older consumers while newer code migrates to reader/executable APIs.

## Risks

- Lifecycle misuse is the largest risk. The header repeatedly states that calling APIs before `hsa_init`, using handles after final `hsa_shut_down`, or destroying readers/code objects before dependent executables is undefined.
- Typed query misuse is easy. Many getters accept `void *value` and rely on the caller to know the exact destination type and sufficient buffer size from comments alone.
- Endianness and machine-model mismatches can become ABI bugs because `hsa_signal_value_t`, pointer-containing structs, and packet layouts vary with compile-time model macros.
- Queue and signal memory ordering is nontrivial. Using relaxed/scoped variants incorrectly can create races that are invisible at compile time.
- Coarse-grained memory ownership rules are strict. Failing to call `hsa_memory_assign_agent` at the right time can make memory visibility assumptions incorrect across agents.
- The API surface is broad and partially deprecated. Mixing old and new executable/code-object flows can create maintenance debt or compatibility confusion.
- Several comments explicitly permit undefined behavior for invalid agent lists, duplicate consumers, wrong queue doorbell handling, invalid waiter sets, or symbol lookup misuse. The header expects disciplined callers.

## Test/Build Signals

- The file has a normal include guard (`HSA_RUNTIME_INC_HSA_H_`) and is designed to be included from both C and C++.
- Build portability is handled through conditional macros for visibility, machine model, and endianness; the explicit `#error` on missing endianness is a useful compile-time sanity check.
- Struct definitions for queues and AQL packets are concrete ABI artifacts, which suggests consumers can and likely do compile-time depend on field offsets and sizes.
- The heavy use of documented return codes is the main runtime test signal in the file itself: correct consumers are expected to validate every API result and branch on specific failure classes.
- Deprecation markers provide migration signals even though `HSA_DEPRECATED` currently expands to nothing; builds will not necessarily warn, so callers must read the API comments rather than rely on compiler diagnostics.
- No unit tests, examples, or inline static assertions are present in this header. Confidence must therefore come from downstream compile compatibility, runtime conformance testing, and careful adherence to the documented contracts.
