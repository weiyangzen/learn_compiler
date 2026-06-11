# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop2.c

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop2.c`
- Main VOP2 driver for newer SoCs: implements plane/crtc atomic logic, AFBC/rotation/scaling/CSC programming, gamma LUT handling, overlay/video-port setup, debugfs state/register dumps, IRQ handling, and component bind/unbind.
- Key pieces are format/modifier conversion helpers, AFBC transform math, `vop2_setup_scale()`, `vop2_setup_csc_mode()`, plane/crtc helper tables, debugfs dump helpers, `vop2_create_crtcs()`, `vop2_win_init()`, and bind-time regmap/clock/GRF setup; behavior is heavily gated by `vop2->version` and `vop2->data->ops`.
- Dependencies include `rockchip_drm_gem` DMA addresses, `rockchip_drm_vop2.h` register maps/ops/data, regmap/syscon/clk/PM, and DRM atomic/debugfs helpers. Risks/study notes: the code has multiple visible SoC-specific sharp edges, including AFBC-only windows on some parts, single-CRTC gamma LUT limits on RK3568, early-return paths in `vop2_enable()` that do not unwind clocks/PM/DMA attach, a suspicious YUV UV-plane address calculation using `fb->obj[0]`, and bind-time per-VP IRQ request failures that are logged but not fatal.
