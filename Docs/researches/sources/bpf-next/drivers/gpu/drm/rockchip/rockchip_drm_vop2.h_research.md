# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop2.h

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop2.h`
- Large register/metadata header for VOP2: declares SoC version IDs, feature bits, window/video-port metadata structs, register enums, register offsets/bitfields, and inline regmap accessors such as `vop2_win_write()` and `vop2_cfg_done()`.
- Important symbols are `struct vop2_win_data`, `struct vop2_video_port_data`, `struct vop2_data`, `struct vop2_ops`, the many `RK3568_*`/`RK3576_*`/`RK3588_*` register definitions, and window register enum `enum vop2_win_regs`.
- Integration role is the hardware ABI between common VOP2 logic and SoC tables. Risk/study note: comments explicitly call out write-mask differences across SoCs and register semantic drift, so reviewers should treat version checks as correctness boundaries, not just optimization branches.
