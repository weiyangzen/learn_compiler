# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop_reg.c

Source group: `group-001803-cf4b390b7ee4`
Grouped report: `Docs/researches/groups/group-001803-cf4b390b7ee4_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop_reg.c`
Purpose: register/capability database for pre-VOP2 Rockchip display controllers plus minimal platform-driver glue. Unlike the VOP2 file, this one is almost entirely declarative.

Important symbols/configuration: `VOP_REG`, `VOP_REG_SYNC`, and `VOP_REG_MASK_SYNC` build `struct vop_reg` descriptors that encode offset/mask/shift plus write semantics; format arrays (`formats_win_full`, `_10`, `formats_win_lite`) and modifier arrays define plane capabilities; SoC-specific `struct vop_win_phy`, `vop_scl_regs`, `vop_intr`, `vop_modeset`, `vop_output`, `vop_common`, `vop_misc`, `vop_afbc`, and `vop_yuv2yuv_phy` instances describe each block; `rk3036_vop`, `px30_vop_big`, `rk3399_vop_big`, etc. aggregate those into per-compatible `struct vop_data`.

Dependencies/integration: depends on `rockchip_drm_vop.h`, `rockchip_vop_reg.h`, and `rockchip_drm_drv.h` for structure definitions, register constants, and component callbacks. It integrates with the Linux component framework through `vop_probe`/`vop_remove` and with OF matching via `vop_driver_dt_match`.

Integration role: this file is the hardware description source that the generic Rockchip VOP driver logic consumes. The driver can stay mostly generic because these tables say which registers implement enable, format, alpha, scaling, interrupts, outputs, LUT size, AFBC, and YUV conversion on each SoC variant.

Risks: data duplication is high, especially where later SoCs reuse earlier register layouts with small differences; wrong `base` offsets or reused `phy` tables can silently misprogram hardware; comments show intentional compromises, such as rk3288 using an overlay plane as cursor because the dedicated cursor path needs special alpha handling.

Study notes: track one SoC end-to-end by following its `vop_data` aggregate back into its `common`, `output`, `intr`, and `win` tables. The register macros carry synchronization semantics, so they are more than plain offsets.
