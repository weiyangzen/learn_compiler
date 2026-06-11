# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_lvds.h

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_lvds.h`
- Register and bitfield definitions for RK3288 LVDS registers and PX30 GRF programming, plus helper macros for split PLL divider fields and write-mask-style GRF updates.
- Important configuration includes LVDS format/output bits (`LVDS_*`), RK3288 register offsets, and PX30 `FIELD_PREP_WM16` helpers such as `PX30_LVDS_FORMAT()` and `PX30_LVDS_VOP_SEL()`.
- Integration role is low-level hardware programming support for `rockchip_lvds.c`. Study note: this file is mostly raw hardware encoding, so it is best read alongside the power/config functions that sequence the writes.
