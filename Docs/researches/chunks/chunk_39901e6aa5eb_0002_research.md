# Chunk Research: chunk_39901e6aa5eb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 2654-5193

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 register-offset header. It contains only C preprocessor register constants: each visible offset macro is paired with a `*_BASE_IDX` macro, and every `*_BASE_IDX` value in this range is `2`.

The range starts inside the preceding HUBP1 address block with the final HUBP1 measurement/MALL status definitions. It then covers HUBPREQ/HUBPRET/cursor/perfmon blocks for HUBP instances 1-3, followed by DPP display-pipe blocks for instances 0-3. The chunk ends inside the DPP3 perfmon block after `regDC_PERFMON14_PERFMON_HI_BASE_IDX`; `regDC_PERFMON14_PERFMON_LOW` and its base index are on the next lines outside this chunk.

## APIs And Data Defined

- The API surface is 2,388 `#define` directives: 1,194 register-offset macros and 1,194 matching `*_BASE_IDX` macros.
- Register macros use generated names beginning with `reg`, for example `regHUBPREQ1_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regCURSOR0_2_CURSOR_POSITION`, `regDSCL1_SCL_HORZ_FILTER_SCALE_RATIO`, and `regCM3_CM_GAMCOR_RAMB_REGION_32_33`.
- Offset macros provide the register offset value. Companion `*_BASE_IDX` macros select a base segment used by token-pasting register-table builders. In this chunk the selected segment is consistently `2`.
- Visible HUBP/HUBPREQ/HUBPRET families include surface pitch, VMID, primary/secondary luma/chroma/meta surface addresses, surface control, flip control, flip interrupt, in-use and earliest-in-use addresses, TTU/QoS controls, VM aperture/TLB controls, prefetch, VBLANK/FLIP/NOM timing parameters, delivery, cursor settings, memory-power controls, p-state force, read-line controls, and status registers.
- Visible cursor families define cursor control, cursor surface address high/low, size, position, hot spot, stereo control, destination offset, memory-power controls, DMDATA address/control/QoS/status, and software DMDATA registers.
- Visible DC perfmon families define standard perf-counter control/state and perfmon high/low/current-value registers for HUBP perfmon instances 8-10 and DPP perfmon instances 11-14.
- Visible DPP pipe families define CNVC configuration and cursor color controls, DSCL scaler/line-buffer/output-buffer controls, CM color-management matrices and gamma-correction LUT/RAM controls, DPP CRC values, and DPP top control/reset/host-read controls for DPP0-DPP3.

Major address-block boundaries visible in this range:

- Lines 2660-2915: tail of HUBP1 plus `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON8`.
- Lines 2918-3223: `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON9`.
- Lines 3226-3531: `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON10`.
- Lines 3534-3947: DPP0 `CNVC_CFG`, `CNVC_CUR`, `DSCL`, `CM`, `DPP_TOP`, and `DC_PERFMON11`.
- Lines 3950-4363: DPP1 equivalent blocks and `DC_PERFMON12`.
- Lines 4366-4779: DPP2 equivalent blocks and `DC_PERFMON13`.
- Lines 4782-5193: DPP3 equivalent blocks through the partial `DC_PERFMON14` block.

## Control Flow

There is no executable control flow in this chunk. It is compile-time register-map data.

The effective control path is indirect:

1. DCN 3.6 code includes this offset header with `dcn_3_6_0_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helpers compute an MMIO address as `BASE(reg<name>_BASE_IDX) + reg<name>`.
4. The resulting addresses populate resource, IRQ, DMUB, HUBP, DSCL, CM, cursor, and perfmon register tables.

Because these macros are consumed through token pasting, their spelling and instance numbering are part of the API contract even though no C symbols or functions are declared here.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes by itself.
- The constants are compile-time data that determine which hardware registers later MMIO operations access.
- Hardware state indirectly addressed through these definitions includes HUBP surface/metadata addresses, VM and TLB configuration, flip and prefetch timing, cursor plane state, DMDATA state, memory-power state, clock measurement/MALL status, scaler and line-buffer state, color-management matrices/LUTs, DPP CRC/debug state, and DC performance counters.
- The repeated instance layout is a state-mapping invariant: corresponding blocks for instances 1, 2, and 3, or DPP instances 0-3, must remain aligned with their hardware pipe number.
- The `*_BASE_IDX` value is as important as the numeric offset. A correct offset paired with the wrong base index would direct access into the wrong register aperture.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header and constructs register-table entries with macros such as `BASE(reg ## reg_name ## _BASE_IDX) + reg ## reg_name` and `BASE(reg ## block ## id ## _ ## reg_name ## _BASE_IDX) + reg ## block ## id ## _ ## reg_name`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and uses `REG_OFFSET_EXP(reg_name)` to populate DMUB DCN register offsets from `reg<name>` and `reg<name>_BASE_IDX`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header and uses `SRI`/`SRI_DMUB` style macros to build IRQ register addresses from generated offset/base-index pairs.
- The field-level companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`; this chunk defines offsets and base selectors only, not masks or shifts.
- Absolute address construction depends on runtime/SoC base data exposed as `ctx->dcn_reg_offsets[seg]` through local `BASE_INNER`/`BASE` macros.
- Higher-level behavior depends on AMD display subsystem code that owns HUBP, HUBPREQ/HUBPRET, cursor, DPP CNVC, DSCL, CM, perfmon, IRQ, and DMUB programming. This header supplies register addresses to those implementations.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single incorrect offset or base index can compile cleanly while redirecting MMIO to the wrong register.
- Offset/base-index pairs are expected to stay synchronized. This chunk has exact visible pairing internally, but it begins and ends inside larger address-block sequences.
- Instance suffixes are semantically significant. Confusing `HUBPREQ1`, `HUBPREQ2`, `HUBPREQ3`, `CNVC_CFG0`-`CNVC_CFG3`, `DSCL0`-`DSCL3`, `CM0`-`CM3`, or `DC_PERFMON8`-`DC_PERFMON14` would program the wrong display pipe or performance monitor.
- Similar repeated block layouts are not proof of interchangeable offsets. Each generated instance has distinct numeric offsets and sometimes distinct base-address comments.
- Gaps in the numeric offset sequence are visible and should not be normalized by hand; they likely reflect reserved or absent hardware registers.
- This is generated hardware contract data. Manual edits are high risk unless backed by the authoritative register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 2654 contain the start of the `dce_dc_dcbubp1_dispdec_hubp_dispdec` block. This chunk only sees its final `HUBP1_HUBP_MEASURE_WIN_CTRL_DPPCLK` and `HUBP1_HUBP_MALL_STATUS` pairs.
- Lines 5194-5195 contain the missing tail of the visible `DC_PERFMON14` block: `regDC_PERFMON14_PERFMON_LOW` and `regDC_PERFMON14_PERFMON_LOW_BASE_IDX`.
- Line 5198 starts the next major `dce_dc_mpc_mpcc0_dispdec` address block, outside this chunk.
- Field meanings, access widths, read/write permissions, and bit layouts require the matching `dcn_3_6_0_sh_mask.h` and hardware documentation; they are not present in this offset-only slice.
- The generator source that explains address-block ordering, reserved gaps, and base-index assignment is not visible in this chunk.
