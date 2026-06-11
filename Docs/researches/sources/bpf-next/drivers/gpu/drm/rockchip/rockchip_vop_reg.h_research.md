# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop_reg.h

Source group: `group-001803-cf4b390b7ee4`
Grouped report: `Docs/researches/groups/group-001803-cf4b390b7ee4_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop_reg.h`
Purpose: central register-offset header for legacy Rockchip VOP generations. It is effectively the low-level ABI between the declarative tables in `rockchip_vop_reg.c` and the actual MMIO blocks.

Important symbols/configuration: large groups of `#define` offsets for rk3288, rk3368, rk3366, rk3399, rk3328, rk3036, rk3126, px30, rk3188, rk3066, and rk3506; names cover global control, window control, scaling, blending, interrupts, AFBC, color processing, LUTs, MMU, and timing registers.

Dependencies/integration: consumed directly by `rockchip_vop_reg.c` macros like `VOP_REG(...)`; the naming convention lets higher-level tables remain readable without embedding raw offsets.

Risks: this header is correctness-critical and difficult to review because it is a dense list of constants. Any wrong offset misroutes register programming with no type safety. The repeated cross-SoC naming also invites accidental reuse of the wrong generation’s constant.

Study notes: use it as a lookup table, not a narrative source. The register blocks are grouped by SoC, so keeping the corresponding `vop_data` open beside it is the fastest way to understand which constants matter for a given variant.
