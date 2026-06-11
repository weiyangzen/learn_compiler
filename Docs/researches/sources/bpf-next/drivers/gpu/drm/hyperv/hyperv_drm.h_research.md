# Research: sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm.h`
- Purpose: shared Hyper-V DRM device structure and cross-file function declarations.
- Important symbols/config: `struct hyperv_drm_device` embeds all DRM objects, screen/VRAM capability state, VMBus protocol buffers, protocol version, and host device pointer; `VMBUS_MAX_PACKET_SIZE` fixes both init/recv buffer size.
- Dependencies: DRM core types and Hyper-V device type.
- Integration role: private ABI joining driver bootstrap, modeset, and protocol code.
- Risks/study notes: `init_buf` and `recv_buf` are reused for synchronous protocol exchanges, so protocol sequencing matters.
