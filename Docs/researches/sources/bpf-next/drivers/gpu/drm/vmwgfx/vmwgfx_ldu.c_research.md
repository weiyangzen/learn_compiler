# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_ldu.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_ldu.c`
- Purpose: implements the legacy display-unit backend using SVGA legacy registers rather than screen objects.
- Important symbols: `struct vmw_legacy_display` tracks active LDUs and the currently pinned framebuffer; `vmw_ldu_commit_list()` programs topology/register state; `vmw_ldu_add_active()` / `vmw_ldu_del_active()` manage active outputs and framebuffer pin/unpin lifecycle.
- Display flow: atomic primary-plane update selects the current framebuffer, updates the active list, commits SVGA register state, and optionally emits `SVGA_CMD_UPDATE` dirty rectangles via `vmw_kms_ldu_do_bo_dirty()` when command FIFO support exists.
- Dependencies/integration: uses generic helpers from `vmwgfx_kms.h`, VKMS vblank hooks, overlay pause/resume while pinning scanout BOs, and `vmw_kms_write_svga()` / `vmw_write()` register programming.
- Configuration: only one display unless `SVGA_CAP_MULTIMON`; topology behavior changes if `SVGA_CAP_DISPLAY_TOPOLOGY` is absent; cursor plane exists only when `vmw_cmd_supported(dev_priv)`.
- Risks/study notes: destruction paths are shared between CRTC/encoder/connector and all funnel into `vmw_ldu_destroy()`, so lifetime assumptions are delicate; framebuffer pinning assumes legacy mode (`active_display_unit == vmw_du_legacy`) and warns otherwise.
