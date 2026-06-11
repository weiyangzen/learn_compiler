# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/dmabuf.h

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/dmabuf.h`
- Purpose: declarations for GVT dma-buf export objects and public APIs.
- Important symbols/config: `struct intel_vgpu_fb_info` captures plane geometry/format/location; `struct intel_vgpu_dmabuf_obj` carries vGPU ownership, object id, kref, initial reference flag, and list linkage.
- Dependencies/integration: shared by `dmabuf.c` and any caller invoking plane query/get-dmabuf flows.
- Risks/study notes: `intel_vgpu_fb_info` embeds a back-pointer to its owning `intel_vgpu_dmabuf_obj`, so callers must respect the lifetime rules implemented in `dmabuf.c`.
