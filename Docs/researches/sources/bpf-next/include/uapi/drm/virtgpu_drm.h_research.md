# Research: sources/bpf-next/include/uapi/drm/virtgpu_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/virtgpu_drm.h`
- Purpose: Virtio GPU DRM UAPI for mapping, command execution, resource creation/info, host transfers, waits, capability queries, blob resources, and context initialization.
- Important symbols/configuration: execution flags include fence-fd import/export and ring selection (`VIRTGPU_EXECBUF_*`); capability params (`VIRTGPU_PARAM_*`) advertise major feature gates like blob resources, host-visible memory, cross-device sharing, and context init; blob memory/flag enums define the modern resource model.
- Core ABI surface: `drm_virtgpu_execbuffer` submits a command blob plus BO handles, optional fence FD, ring index, and syncobj arrays with versioned stride; classic 3D resources use `drm_virtgpu_resource_create` and transfer structs; newer shared resources use `drm_virtgpu_resource_create_blob`; context configuration is extensible through `drm_virtgpu_context_init` and `drm_virtgpu_context_set_param`.
- Dependencies/integration: depends on `drm.h`; integrates GEM-style BO handles with virtio/host resources, multiple capset families (`VIRGL`, `VENUS`, `CROSS_DOMAIN`, etc.), syncobj/timeline-style points, and event delivery (`VIRTGPU_EVENT_FENCE_SIGNALED`).
- Risks/study notes: the ABI is feature-gated and version-sensitive, so callers must query params/capsets instead of assuming support. Blob resource rules are nuanced, especially around host3D vs guest memory and optional creation commands. Study execbuffer first, then resource models, then context-init capability negotiation.
