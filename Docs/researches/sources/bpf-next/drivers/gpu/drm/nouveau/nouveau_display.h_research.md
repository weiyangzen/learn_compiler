# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_display.h

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_display.h`
- Purpose: display-layer public interface and `struct nouveau_display`.
- Important symbols/config: `struct nouveau_display` holds backend callbacks, NVIF display object, DRM property handles, suspend atomic state, and supported format modifiers. Exported APIs cover lifecycle, vblank, scanoutpos, dumb-create, HDMI mode set, framebuffer layout decode, and framebuffer creation.
- Dependencies/integration: shared by connector/KMS code and backend implementations.
- Risks/study notes: the header makes clear that backend-specific display objects sit behind a common front-end, but does not expose backend internals.
