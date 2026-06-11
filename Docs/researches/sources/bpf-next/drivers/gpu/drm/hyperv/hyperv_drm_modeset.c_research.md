# Research: sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_modeset.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_modeset.c`
- Purpose: simple KMS implementation for Hyper-V using a single shadow-backed primary plane, one CRTC, one connector, and dirty-rectangle propagation into VRAM/VSP.
- Important symbols/config: only `DRM_FORMAT_XRGB8888` is supported; `hyperv_plane_atomic_update()` iterates damage clips, blits changed regions into cacheable VRAM, and sends `SYNTHVID_DIRT`; connector exposes virtual modes capped by host-advertised maxima.
- Dependencies: DRM atomic/shadow-plane/damage/panic/vblank helpers, Hyper-V protocol functions, shared VRAM pointer in `hyperv_drm_device`.
- Integration role: userspace-visible display model layered atop the synthetic video transport.
- Risks/study notes: no scaling/rotation/modifier flexibility beyond linear XRGB8888; enable path assumes `plane_state->fb` exists when CRTC is enabled; dirty updates are ignored if host says `dirt_needed == false`.
