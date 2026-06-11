# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop.c

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop.c`
- Main VOP1 display controller driver: owns CRTC/plane atomic ops, register programming, scaling, AFBC enablement, gamma LUT updates, vblank/flip completion, IRQ handling, clock/reset/runtime-PM sequencing, and component bind/unbind.
- Core structures/macros are `struct vop`, `struct vop_win`, register access helpers (`VOP_*`, `vop_reg_set()`), format conversion helpers, `scl_vop_cal_scl_fac()`, plane/crtc helper tables, `rockchip_drm_wait_vact_end()`, and `vop_component_ops`; encoder state comes through `rockchip_crtc_state`.
- Depends on hardware-description tables from `rockchip_drm_vop.h`, GEM DMA addresses, RGB helper, and DRM atomic/vblank/self-refresh helpers. Risks/study notes: many hardware constraints are enforced late in atomic checks (YUV alignment, AFBC limits, one AFBC plane per CRTC); enable/disable paths rely on DSP-hold and line-flag interrupts with timeouts; win0 alpha blending has an explicit workaround; register writes are shadowed in `regsbak`, so cached state correctness is critical.
