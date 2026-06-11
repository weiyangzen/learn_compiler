# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_crtc.h

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_crtc.h`
- Purpose: CRTC object definition used by display code.
- Important symbols/config: `struct nouveau_crtc` embeds `drm_crtc`, NVIF head/vblank event, cached DPMS/cursor/LUT/fb state, and function pointers for save/restore and cursor operations.
- Dependencies/integration: referenced by display scanout/vblank code, connector association helpers, and generation-specific display backends.
- Risks/study notes: header only; behavior is supplied elsewhere. The cached `fb`/`cursor` state suggests older display backends directly program offsets and cursor visibility.
