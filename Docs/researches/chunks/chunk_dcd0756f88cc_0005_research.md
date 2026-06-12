# Chunk Research: chunk_dcd0756f88cc_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 10085-12640

## Scope

This chunk is part of the generated AMD DCN 3.2.0 register shift/mask header. It exports C preprocessor constants of the form `<register>__<field>__SHIFT` and `<register>__<field>_MASK`; it contains no functions, structs, runtime branches, or software-owned variables.

The slice starts at the final mask for `HUBPREQ3_PREFETCH_SETTINGS_C` and continues through the rest of the pipe-3 HUBPREQ timing/status fields, the pipe-3 HUBPRET return/crossbar and cursor blocks, DPP0 converter/scaler/color-management/top blocks, and DPP1 converter/scaler/color-management blocks. It ends mid-register at `CM1_CM_GAMCOR_RAMB_REGION_28_29__CM_GAMCOR_RAMB_EXP_REGION28_LUT_OFFSET__SHIFT`, so the remaining fields for that register continue in the next chunk.

## Exported API Surface

The only API surface is macro definitions consumed by AMD display register table builders and register helper macros.

Visible macro families:

- `HUBPREQ3_*`: vblank, flip, nominal, per-line delivery, cursor delivery, reference-to-pixel frequency, DRQ limit, request-memory power control/status, VM request timing, UCLK p-state force, and status register fields for display pipe 3.
- `HUBPRET3_*`: DET buffer base, pack/crossbar controls, DMROB/PIXCDC memory power control/status, read-line window programming, vblank/read-line interrupt mask/type/clear/status fields, and read-line status/value fields.
- `CURSOR0_3_*`: hardware cursor enable/mode/request/chunking/TMZ/pitch, surface address, size, position, hot spot, stereo controls, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software payload fields.
- `CNVC_CFG0_*` and `CNVC_CFG1_*`: DPP converter pixel format, format conversion, alpha enable, bypass, clamp, channel crossbar, floating-point bias/scale, color keyer ranges, alpha LUT, pre-dealpha, pre-CSC matrices for both banks, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0_*` and `CNVC_CUR1_*`: DPP cursor converter enable, expansion, pixel inversion, ROM/mode, pixel-alpha modulation, update-pending, two cursor colors, and cursor FP scale/bias.
- `DSCL0_*` and `DSCL1_*`: scaler coefficient RAM selection/data, scaler modes, tap counts, 2-tap controls, manual replication, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom fields, black color, update/autocal, overscan, OTG blanking, RECOUT/MPC size, line-buffer data/memory/counter fields, DSCL memory power, output-buffer control, and OBUF memory power.
- `CM0_*` and `CM1_*`: color-management bypass/update state, post-CSC matrices for main and banked coefficients, gamut-remap matrices, bias, gamma-correction control/LUT access, gamma RAM A/B PWL start/slope/base/end/offset/region programming, HDR multiplier and memory/debug fields for CM0, and the corresponding CM1 sequence through the beginning of RAMB region 28/29.
- `DPP_TOP0_*`: DPP top-level clock/rate/visual-confirm controls, software reset, CRC values/control, and host-read control.

## Control Flow

There is no executable control flow in this header chunk. The effective control flow is compile-time expansion:

1. DCN 3.2 source includes `dcn_3_2_0_offset.h` for register addresses and this file for field shifts and masks.
2. Resource code creates per-block register, shift, and mask tables using token-pasting macros such as `SRI(...)`, `TF_SF(...)`, and `HUBP_SF(...)`.
3. Runtime DPP/HUBP code receives those tables during object construction, then calls `REG_SET`, `REG_UPDATE`, `REG_GET`, and related helpers. Those helpers apply the shift/mask values exported here to pack and unpack hardware register fields.

The visible DPP0 and DPP1 sections are repeated instance blocks. Generic DPP register-list macros are written against instance-0 names such as `DSCL0_*`, `CNVC_CFG0_*`, and `CM0_*`; resource macros bind those logical fields to instance-specific register addresses for each DPP instance.

## State Represented

This chunk describes hardware-visible DCN display state:

- Memory request timing state: HUBPREQ vblank/flip/nominal PTE, VM, metadata, per-line delivery, cursor delivery, DRQ, ref-clock conversion, and urgent/p-state/self-refresh status fields.
- HUBPRET return path state: DET buffer placement, component crossbar selection, packing behavior, read-line windows, vblank/read-line interrupt latches, and DMROB/PIXCDC memory power state.
- Cursor fetch and cursor converter state: cursor address, dimensions, hot spot, stereo offset, destination offset, TMZ, chunking, memory power, DMDATA transfer control, DMDATA QoS, and software DMDATA handoff.
- Converter state: input pixel format, alpha handling, color keying, format expansion, channel crossbar, fixed/floating conversion bias and scale, pre-degamma, pre-dealpha/re-alpha, and pre-CSC coefficients.
- Scaler state: coefficient RAM indexing/data, luma/chroma scaling ratios, filter phase initialization, tap counts, 2-tap sharpness, manual replication, overscan, line-buffer partitioning, output geometry, update pending, and DSCL/OBUF memory power state.
- Color-management state: CM bypass/update, post-CSC, gamut remap, bias, gamma correction mode/select/current state, LUT index/data/control, RAM A/B piecewise-linear region metadata, memory power, HDR multiplier, and debug index/data.
- DPP top state: clock enables/rate controls, visual-confirm selection, soft reset, CRC capture/selection, and host read control.

## Dependencies and Integration

Direct DCN 3.2 include sites in this repository include `dmub_dcn32.c`, GPIO factory/translate code, IRQ service, clock manager, and `dcn32_resource.c`, all of which include the paired offset and shift/mask headers.

The strongest local integration is in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`, where `DPP_REG_LIST_DCN30_COMMON_RI(id)` builds DPP register address tables and `DPP_REG_LIST_SH_MASK_DCN30_COMMON(__SHIFT/_MASK)` builds the matching shift/mask tables. `dpp32_construct()` then stores those tables in each `struct dcn3_dpp`. The fields visible in this chunk are used by DPP functions such as `dpp3_program_gamcor_lut`, `dpp1_dscl_set_scaler_manual_scale`, `dpp3_cnv_setup`, `dpp3_cm_set_gamut_remap`, cursor setup, HDR multiplier setup, and DPP clock control through those tables.

HUBP integration is indirect but important. `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn32/dcn32_hubp.h` extends the DCN 3.1 HUBP mask/shift list, and those lists reference canonical instance-0 names such as `HUBPREQ0_*`, `HUBPRET0_*`, and `CURSOR0_0_*`. The pipe-3 definitions in this chunk are the instance-specific generated counterparts paired with pipe-3 address macros in the offset header.

## Risks

- These constants are generated hardware ABI. A wrong shift or mask can silently write the wrong hardware bits, causing display corruption, incorrect scaling/color output, cursor faults, bad vblank/read-line interrupts, underflow, or broken power gating.
- Token-pasted macro names are part of the build contract. Renaming, removing, or changing one macro can break register table generation even though this file has no direct function calls.
- Instance duplication creates drift risk. `CNVC_CFG0`/`CNVC_CFG1`, `DSCL0`/`DSCL1`, and `CM0`/`CM1` should remain structurally aligned unless the ASIC spec intentionally differs.
- Several masks occupy high bits, including `0x80000000L` and `0xFFFF0000L`; consumers should treat them as unsigned 32-bit register masks. Ad hoc signed arithmetic would be fragile.
- Power-control masks combine multi-bit force fields with adjacent disable bits. A mask or shift mismatch can force display SRAMs, line buffers, gamma RAMs, cursor memory, or HUBPREQ/HUBPRET memories into unintended power states.
- The chunk boundary cuts through register groups at both ends, so a per-file merge must reconcile adjacent chunks before claiming complete macro coverage for `HUBPREQ3_PREFETCH_SETTINGS_C` and `CM1_CM_GAMCOR_RAMB_REGION_28_29`.

## Unresolved Cross-Chunk References

- Previous chunk: contains the register comment and shift for `HUBPREQ3_PREFETCH_SETTINGS_C__VRATIO_PREFETCH_C`; this chunk starts with only its mask at line 10085.
- Previous chunk: contains earlier pipe-3 HUBPREQ surface, VM, TTU, blank, destination, and prefetch fields needed for a complete pipe-3 request-path summary.
- Previous chunk or earlier file sections: contains pipe-0 definitions used as canonical names in DPP and HUBP shift/mask table macros, useful for validating instance alignment against the pipe-3 and DPP0/DPP1 definitions here.
- Next chunk: continues `CM1_CM_GAMCOR_RAMB_REGION_28_29` with the remaining shifts/masks and likely continues CM1 RAMB regions 30/31 and 32/33 plus later CM1 fields.
- Whole-file merge should pair this shift/mask coverage with `dcn_3_2_0_offset.h` to verify that each visible register group has matching address/base-index macros for the relevant DCN 3.2 instances.
