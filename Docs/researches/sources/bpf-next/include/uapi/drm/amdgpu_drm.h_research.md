# Research: sources/bpf-next/include/uapi/drm/amdgpu_drm.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/drm/amdgpu_drm.h`
Purpose: large public UAPI surface for the AMDGPU DRM driver: GEM/VM/CS/context/user queue/info ioctls and all associated structs/flags.

- Important symbols/config: ioctl IDs `DRM_AMDGPU_*` and `DRM_IOCTL_AMDGPU_*`; memory domains `AMDGPU_GEM_DOMAIN_*`; create flags `AMDGPU_GEM_CREATE_*`; BO list ops; context ops/priorities/reset flags; user queue create/free ops and MQD payload structs; sync/wait structs; VM ops and VA mapping flags; hardware IP ids `AMDGPU_HW_IP_*`; CS chunk ids and chunk payload structs; fence export enum; `AMDGPU_INFO_*` query namespaces and their many subqueries; numerous info-return structs such as `drm_amdgpu_info_device`, `drm_amdgpu_info_hw_ip`.
- Dependencies: base `drm.h`; standard Linux integer typedefs via that include; many IOCTL macros from DRM core.
- Integration role: userspace/kernel contract for Mesa, ROCm-adjacent tooling, profiling tools, queue management, BO allocation/mapping, VM updates, GPU submission, fence/syncobj integration, and device capability discovery.
- Risks: extremely ABI-dense. Many fields are raw user pointers cast as `__u64`; sizes/alignments and array counts must match exactly. Flag namespaces overlap by sub-API. Some interfaces are explicitly unstable in quality rather than ABI, e.g. `AMDGPU_GEM_USERPTR`. Query structs often depend on subquery interpretation.
- Study notes: useful mental split is: allocation (`GEM_*`), execution (`CS`, `WAIT_*`, user queues), address space (`VM`, `GEM_VA`), control (`CTX`, `SCHED`), and introspection (`INFO`).
