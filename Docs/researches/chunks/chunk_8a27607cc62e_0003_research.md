# Chunk Research: chunk_8a27607cc62e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`  
Line range: 5586-8103

## Scope And Purpose

This chunk is part of the generated DCN 4.2.0 register offset header. It exports C preprocessor constants mapping display hardware register symbolic names to MMIO offsets, plus paired `*_BASE_IDX` constants that select an entry from `ctx->dcn_reg_offsets[]` in consumers. There are no functions, structs, runtime branches, or executable statements in this slice.

The visible register groups cover the tail of DCBUBP/HUBP instance 2, the full DCBUBP/HUBP instance 3 block, and DPP pipe instances 0 through most of 3. Most constants have `*_BASE_IDX 2`, so consumers compute final addresses as `ctx->dcn_reg_offsets[2] + reg...`.

## APIs And Exported Macros

The public API is the macro namespace. Each hardware register is represented by two macros:

- `reg<block>_<register>`: register offset value, such as `regHUBP3_DCSURF_SURFACE_CONFIG 0x0879`, `regDPP_TOP0_DPP_CONTROL 0x0cc5`, or `regCM3_CM_GAMCOR_RAMA_OFFSET_R 0x11cf`.
- `reg<block>_<register>_BASE_IDX`: base-index selector used by address-building macros, consistently `2` in this chunk.

Major visible macro families:

- `regHUBPREQ2_*`, `regHUBPRET2_*`, `regCURSOR0_2_*`, `regDC_PERFMON8_*`: tail of HUBP/DCBUBP instance 2, including p-state/status, read-line control, cursor surface/DMDATA/3DLUT, and perf counter registers.
- `regHUBP3_*`, `regHUBPREQ3_*`, `regHUBPRET3_*`, `regCURSOR0_3_*`, `regDC_PERFMON9_*`: HUBP/DCBUBP instance 3 register offsets for surface layout, viewport, request sizing, memory/MALL/VM, flip/prefetch/timing state, cursor, 3DLUT, and perfmon.
- `regDPP_TOP[0-3]_*`: DPP top-level control, soft reset, CRC result/control, and host read control for DPP instances 0-3.
- `regCNVC_CFG[0-3]_*`: input conversion and pre-processing registers for pixel format, format control, floating-point bias/scale, color/luma keying, alpha LUTs, pre-dealpha, pre-CSC, pre-degamma, and pre-realpha.
- `regCM_CUR[0-3]_*`: cursor color-management registers for cursor mode, colors, FP scale/bias, and cursor matrix coefficients.
- `regDSCL[0-3]_*`: scaler, line-buffer, overscan, RECOUT/MPC sizing, memory power, EASF/ringing/blur-filter, iSharp, and scaler coefficient/control registers.
- `regCM[0-3]_*`: post color-management, gamma-correction, histogram, memory power, debug, de-alpha, coefficient-format, and LUT/region registers. The chunk includes complete `CM0`, `CM1`, and `CM2` sections but stops partway through `CM3`.

The address-block comments preserve generated grouping metadata, for example `dce_dc_dpp0_dispdec_dscl_dispdec` with base address `0x0`, `dce_dc_dpp1_dispdec_dscl_dispdec` with base address `0x5ac`, `dce_dc_dpp2_dispdec_dscl_dispdec` with base address `0xb58`, and `dce_dc_dpp3_dispdec_dscl_dispdec` with base address `0x1104`.

## Control Flow

There is no local control flow. The important downstream flow is macro expansion in DCN 4.2 initialization:

1. `dcn42_resource.c` includes this offset header and defines `BASE(seg)`, `SRI_ARR`, `SR`, and related macros that add `reg...` to `ctx->dcn_reg_offsets[reg..._BASE_IDX]`.
2. `dcn42_resource.h` uses names from this chunk in `DPP_REG_LIST_DCN42_COMMON_RI(id)` and `HUBP_REG_LIST_DCN42_RI(id)`.
3. `dcn42_resource.c` expands those lists into `dpp_regs[4]` and `hubp_regs[4]`, making these offsets part of the runtime register tables used by DPP and HUBP objects.
4. `dcn42_dpp.h` supplies matching shift/mask lists for many DPP-side names in this chunk, including `CM0`, `CNVC_CFG0`, `CM_CUR0`, `DSCL0`, and `DPP_TOP0` fields. The resource macros instantiate instance-specific offsets via the `id` suffix.
5. `dcn42_hubp.h` extends HUBP masks for DCN 4.2 3DLUT registers, including `CURSOR0_0_HUBP_3DLUT_*`; the same pattern applies to instance 2 and 3 offset definitions visible here through `SRI_ARR(..., CURSOR0_, id)`.

## State Model

This chunk does not hold mutable software state. It defines static hardware address metadata used to access mutable display-engine state elsewhere.

Hardware state represented by the offsets includes:

- HUBP surface, viewport, VM, MALL, prefetch, flip, timing, cursor, DMDATA, and 3DLUT state for instances 2 and 3.
- DPP top-level enable/reset/CRC state for pipes 0-3.
- CNVC format conversion, alpha, color keying, pre-CSC, and degamma state for DPP pipes 0-3.
- CM cursor and post color-management state, including gamma LUT programming and histogram state.
- DSCL scaler and line-buffer state, including tap programming, RECOUT/MPC dimensions, overscan, EASF/iSharp tuning, and memory power state.
- Perfmon counter state for HUBP instance 2 and 3 perfmon blocks.

Because all visible `*_BASE_IDX` values are `2`, correctness depends on the DCN 4.2 context initializing base segment index 2 to the correct MMIO aperture for these DCN display blocks.

## Dependencies

Direct include consumers visible in this repository include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`

The most relevant local macro dependencies are:

- `dcn42_resource.c`: `SR`, `SRI`, `SRI_ARR`, and array initialization macros that require exact `reg...` and `reg..._BASE_IDX` token names.
- `dcn42_resource.h`: `DPP_REG_LIST_DCN42_COMMON_RI(id)` and `HUBP_REG_LIST_DCN42_RI(id)` reference DPP/HUBP names defined in this chunk.
- `dcn42_dpp.h`: `DPP_REG_LIST_SH_MASK_DCN42_COMMON(mask_sh)` references corresponding field definitions from `dcn_4_2_0_sh_mask.h`.
- `dcn42_hubp.h`, `dcn35_hubp.h`, and inherited HUBP headers: field masks and HUBP programming functions rely on these offsets lining up with matching shift/mask entries.

The sibling `dcn_4_2_0_sh_mask.h` must define fields matching these register names. If an offset is added, removed, or renamed here without updating shift/mask and register-list macros, compilation will fail or register programming may target the wrong MMIO address.

## Risks And Fragility

- Generated-name fragility: callers synthesize macro names with token pasting, such as `reg##block##id##_##reg_name`. A small spelling drift in `HUBPREQ3`, `CNVC_CFG3`, `CM_CUR3`, or `CURSOR0_3` breaks builds or silently prevents a register from being listed.
- Base-index risk: all visible offsets use base index `2`. If base-index metadata is wrong, every affected DPP/HUBP address is shifted into the wrong segment even when the offset constants themselves are correct.
- Partial instance coverage in this chunk: `HUBPREQ2` and `CM3` are cut by chunk boundaries. Any whole-file analysis must combine adjacent chunks before deciding whether those families are complete.
- Cross-file synchronization: offset values must match `dcn_4_2_0_sh_mask.h` and the DCN 4.2 resource lists. The report only verifies visible references, not hardware specification correctness.
- Repeated register patterns across instances can hide copy/paste or generator bugs. DPP0, DPP1, DPP2, and DPP3 use similar register families with different offset ranges; an incorrect single value could affect one display pipe only.
- Register address gaps are visible in several blocks, such as HUBPREQ flip-control gaps and CM/DSCL reserved regions. These may be intentional hardware holes; consumers must not infer dense address arrays from this header.

## Unresolved Cross-Chunk References

- Lines 5586-5594 start in the middle of `regHUBPREQ2_*`. Earlier `HUBPREQ2` surface, VM, prefetch, and timing macros are outside this chunk.
- The chunk ends at line 8103 with `regCM3_CM_GAMCOR_RAMA_OFFSET_R`; the paired `_BASE_IDX` and remaining `CM3` RAMA/RAMB region, histogram, memory, debug, and later CM registers continue in the next chunk.
- Header guard closure, any later address blocks, and the full file-level export set are outside this range.
- Field-level semantics for all registers are unresolved here and depend on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`.
- Runtime behavior of the register writes is outside this header and must be read in DPP/HUBP implementations such as `dcn10_dpp*.c`, `dcn401_dpp*.c`, `dcn42_dpp.c`, `dcn10_hubp.c`, `dcn35_hubp.c`, and `dcn42_hubp.c`.
