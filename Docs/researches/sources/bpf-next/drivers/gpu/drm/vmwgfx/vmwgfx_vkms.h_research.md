# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_vkms.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_vkms.h`
- Purpose: VKMS-facing declarations for vmwgfx.
- Important symbols: lifecycle (`vmw_vkms_init`, `vmw_vkms_cleanup`), lock helpers, vblank hooks, CRTC atomic hooks, CRC source APIs, and `vmw_vkms_set_crc_surface()`.
- Dependencies/integration: header for vmwgfx KMS/STDU code to call into the VKMS implementation.
- Risks/study notes: the API surface shows VKMS is optional and split across global init and per-CRTC hooks; call ordering matters, especially around modeset lock and CRC surface replacement.
