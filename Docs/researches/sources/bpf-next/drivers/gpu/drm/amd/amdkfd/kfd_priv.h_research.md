# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_priv.h

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_priv.h`
- Purpose: main internal KFD contract header; defines device/process/queue data structures, module-parameter knobs, cross-module helpers, CRIU structs, and packet/MQD manager interfaces.
- Important symbols/configuration: `KFD_GC_VERSION`, `KFD_SUPPORT_XNACK_PER_PROCESS`, `KFD_UNMAP_LATENCY_MS`, `QUEUE_IS_ACTIVE`, `struct queue_properties`, `struct queue`, `struct qcm_process_device`, `struct kfd_process_device`, `struct kfd_process`, `struct packet_manager`, `struct packet_manager_funcs`, `struct scheduling_resources`, `enum kfd_unmap_queues_filter`, `enum kfd_queue_type`, `enum kfd_config_dequeue_wait_counts_cmd`.
- Dependencies: broad Linux, DRM, AMDGPU, MMU notifier, and KFD/AMDGPU shared interfaces.
- Integration role: nearly every file in this subset includes it; it is the shared schema for DQM/PQM/process management, packet emission, queue memory validation, CWSR, debug, and CRIU.
- Risks: very high coupling; many exposed globals/module params alter behavior at runtime; CRIU structs and packet-manager vtables act like internal ABI and must stay in sync with userspace/kernel restore code.
- Study notes: for this subset, start with `queue_properties`, `qcm_process_device`, `packet_manager_funcs`, and the function declarations around PQM/PM/MQD managers.
