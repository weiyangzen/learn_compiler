# Research: sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_proto.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_proto.c`
- Purpose: implements the Hyper-V synthetic video protocol over VMBus: version negotiation, VRAM advertisement, situation updates, cursor suppression, dirty-rect signaling, resolution discovery, and receive-path event handling.
- Important symbols/config: packed message structs mirror wire protocol; version negotiation prefers Win10 (`3.5`) then Win8 (`3.2`); supported-resolution query populates max/preferred mode limits when available.
- Dependencies: Hyper-V channel send/recv/open/close APIs, DRM logging, shared buffers/completion from `hyperv_drm_device`.
- Integration role: transport/control plane used by the DRM driver and KMS code.
- Risks/study notes: synchronous waits use a shared completion and shared init buffer, so overlapping requests would be unsafe; `hyperv_receive_sub()` copies full packet-sized buffers regardless of actual message size; cursor hiding is a host-compatibility workaround, not an optional feature.
