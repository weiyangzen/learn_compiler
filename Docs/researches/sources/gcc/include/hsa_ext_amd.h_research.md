# Research: sources/gcc/include/hsa_ext_amd.h

## Purpose
This header defines AMD-specific HSA runtime extensions on top of the base HSA and image extension APIs. Its surface covers vendor packet formats, agent and region queries, profiling, enhanced signal operations, queue control, memory-pool management, asynchronous copies, host-memory locking, interop and IPC, event handling, deallocation callbacks, and SVM attribute management.

## Important APIs/data structures
- Versioning and packet definitions:
  - `HSA_AMD_INTERFACE_VERSION_MAJOR`
  - `HSA_AMD_INTERFACE_VERSION_MINOR`
  - `hsa_amd_packet_type_t`
  - `hsa_amd_vendor_packet_header_t`
  - `hsa_amd_barrier_value_packet_t`
- Extended status and metadata enums:
  - `HSA_STATUS_ERROR_INVALID_MEMORY_POOL`
  - `HSA_STATUS_ERROR_MEMORY_APERTURE_VIOLATION`
  - `HSA_STATUS_ERROR_ILLEGAL_INSTRUCTION`
  - `HSA_STATUS_ERROR_MEMORY_FAULT`
  - `HSA_STATUS_CU_MASK_REDUCED`
  - `hsa_amd_agent_info_t`
  - `hsa_amd_region_info_t`
  - `hsa_amd_coherency_type_t`
- Profiling and signal APIs:
  - `hsa_amd_profiling_set_profiler_enabled`
  - `hsa_amd_profiling_async_copy_enable`
  - `hsa_amd_profiling_get_dispatch_time`
  - `hsa_amd_profiling_get_async_copy_time`
  - `hsa_amd_profiling_convert_tick_to_system_domain`
  - `hsa_amd_signal_create`
  - `hsa_amd_signal_value_pointer`
  - `hsa_amd_signal_async_handler`
  - `hsa_amd_async_function`
  - `hsa_amd_signal_wait_any`
- Memory-pool and copy surface:
  - `hsa_amd_memory_pool_t`
  - `hsa_amd_memory_pool_info_t`
  - `hsa_amd_memory_pool_link_info_t`
  - `hsa_amd_agent_iterate_memory_pools`
  - `hsa_amd_memory_pool_allocate`
  - `hsa_amd_memory_pool_free`
  - `hsa_amd_memory_async_copy`
  - `hsa_amd_memory_async_copy_rect`
  - `hsa_amd_agents_allow_access`
  - `hsa_amd_memory_pool_can_migrate`
  - `hsa_amd_memory_migrate`
- Host and interop memory support:
  - `hsa_amd_memory_lock`
  - `hsa_amd_memory_lock_to_pool`
  - `hsa_amd_memory_unlock`
  - `hsa_amd_memory_fill`
  - `hsa_amd_interop_map_buffer`
  - `hsa_amd_interop_unmap_buffer`
  - `hsa_amd_image_create`
- Introspection, IPC, and events:
  - `hsa_amd_pointer_info_t`
  - `hsa_amd_pointer_info`
  - `hsa_amd_pointer_info_set_userdata`
  - `hsa_amd_ipc_memory_create`
  - `hsa_amd_ipc_memory_attach`
  - `hsa_amd_ipc_memory_detach`
  - `hsa_amd_ipc_signal_create`
  - `hsa_amd_ipc_signal_attach`
  - `hsa_amd_event_t`
  - `hsa_amd_register_system_event_handler`
  - `hsa_amd_queue_set_priority`
  - `hsa_amd_register_deallocation_callback`
  - `hsa_amd_deregister_deallocation_callback`
  - `hsa_amd_svm_attributes_set`
  - `hsa_amd_svm_attributes_get`
  - `hsa_amd_svm_prefetch_async`

## Control flow
The header exposes several distinct workflows. Device-management code can query AMD-specific agent, region, and queue properties, then tune coherency mode, profiling, CU masks, and queue priority. Memory-management code can enumerate pools, inspect accessibility, allocate from a pool, enable cross-agent access, migrate data, or issue asynchronous copies guarded by dependency signals and completion signals. Host interoperability code can pin host memory, map foreign buffers, or create opaque-format images for interop scenarios. Introspection and sharing paths query pointer ownership, attach user metadata, and export memory or signals for IPC. Finally, SVM callers can set page-granularity attributes, query access state, and schedule asynchronous prefetch to agents. The header itself contains no implementations, but its comments define the ordering constraints between these calls very tightly.

## Dependencies
- Includes `hsa.h` and `hsa_ext_image.h`.
- Uses many base HSA types such as `hsa_agent_t`, `hsa_signal_t`, `hsa_queue_t`, `hsa_status_t`, `hsa_wait_state_t`, `hsa_access_permission_t`, and `hsa_dim3_t`.
- Relies on `HSA_API` linkage annotations and C++ `extern "C"` wrapping.
- Several APIs depend conceptually on ROCr runtime behavior, GPU SDMA support, interprocess shared-memory support, and vendor-specific image layouts.

## Integration points
This header is the main AMD vendor-extension seam for HSA consumers that need functionality beyond the generic standard. It integrates queue packets with AMD GPUs, exposes memory-pool topology and NUMA-like relationships, connects runtime signals with asynchronous callbacks, and bridges HSA memory with external graphics or IPC ecosystems. The pointer-info and SVM attribute surfaces also make it a key inspection and policy-control layer for higher-level runtimes.

## Risks
- Many APIs document undefined behavior for mismatched agents, overlapping regions, incorrect lengths, invalid pool accessibility, or misuse of completion and dependency signals.
- Several features are provisional, deprecated, or vendor-specific, which increases compatibility risk across runtime versions and hardware generations.
- Memory coherency requirements are strict and often externalized to the caller, especially for async copy, interop mappings, and host-memory locking.
- Handle lifetimes are subtle: images, IPC attachments, mapped buffers, pointer metadata, and deallocation callbacks all have different ownership and teardown rules.
- Event handling and async callbacks execute in runtime-managed contexts, so reentrancy and ordering assumptions in client code can easily be wrong.

## Test/build signals
The interface-version macros are the clearest build-time signal for consumers binding directly to this ABI. Compilation also exercises a large number of typed handles, callback signatures, and enum contracts shared with the base HSA headers. Runtime validation is more important here than in smaller headers: successful status returns depend on platform initialization, hardware capability, memory-pool topology, SDMA presence, and IPC support, so integration tests need to cover those environment-dependent branches explicitly.
