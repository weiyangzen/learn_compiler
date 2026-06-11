# Research: sources/bpf-next/include/uapi/drm/xe_drm.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/drm/xe_drm.h`
- Purpose: primary Xe DRM uAPI header. It defines ioctl numbers, query payloads, execution/memory-management structs, observation/OA/EU-stall interfaces, and RAS identifier enums. This is ABI-critical and explicitly constrained for backward compatibility.
- Important symbols/configuration: `DRM_XE_*` ioctl ordinals and `DRM_IOCTL_XE_*` encodings; extensibility via `drm_xe_user_extension` and `drm_xe_ext_set_property`; device queries (`DRM_XE_DEVICE_QUERY_*`) returning flexible-array payloads like engines, mem regions, GT list, topology, OA units, EU stall; core runtime objects include GEM (`drm_xe_gem_create`), VM (`drm_xe_vm_create`, `drm_xe_vm_bind*`, `drm_xe_madvise`, `drm_xe_vm_get_property`), exec queues, syncs, exec submission, user fences, observation streams.
- Dependencies/integration: depends on generic DRM UAPI (`drm.h`) and Linux fixed-width types. It is the contract between userspace driver stacks and the kernel Xe driver for scheduling, address-space control, profiling, protected content, and telemetry.
- Risks: many flexible arrays and pointer-as-`__u64` fields require strict size probing and alignment; numerous MBZ/reserved fields imply forward-compat validation; bitmasks often index returned region/GT arrays directly, so userspace must not assume ordering; PAT/coherency/compression semantics are generation-specific and easy to misuse.
- Study notes: mentally group the file into query path, memory/VM path, exec/sync path, observation path, then PXP/RAS. Pay attention to two-step “size=0 then allocate” query patterns and to extension-chain usage, which is the main ABI evolution mechanism.
