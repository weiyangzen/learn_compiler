# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop.h

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop.h`
- Hardware description header for VOP1: defines AFBC modifier policy, register descriptor structs (`vop_reg`, `vop_win_phy`, `vop_data`, etc.), interrupt/alpha/scaling enums, and inline scaling/load-balance helpers.
- Important configuration includes `ROCKCHIP_AFBC_MOD`, `VOP_FEATURE_OUTPUT_RGB10`, `VOP_FEATURE_INTERNAL_RGB`, interrupt bit layouts, alpha blend bitfield builders, and scaling helpers like `scl_get_scl_mode()` / `scl_vop_cal_lb_mode()`.
- Integration role is table-driven: SoC-specific data fill these structs, and `rockchip_drm_vop.c` interprets them generically. Risk/study note: comments document semantic mismatches that matter for ABI compatibility, especially AFBC modifier expectations and version-sensitive RGB/BGR swap behavior.
