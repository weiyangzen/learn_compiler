# Chunk Research: chunk_2b4c71b8555d_0021

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 49915-52384

## Scope

This chunk is a generated AMD DCN 4.2 register field shift/mask header slice. It contains no functions, types, or executable statements; its API surface is the set of preprocessor constants named `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. These constants are consumed by AMD display register helper macros such as `REG_UPDATE`, `REG_GET`, `SRI`, `SRI_ARR`, and `SE_SF` after the paired offset header supplies register addresses.

The range begins at `DSCC3_DSCC_PPS_CONFIG10` and ends inside `APG6_APG_MEM_PWR`. The final `APG6_APG_MEM_PWR` register is cut mid-definition by the chunk boundary: this chunk includes the shifts plus `APG_MEM_PWR_DIS_MASK` and `APG_MEM_PWR_FORCE_MASK`, while `APG_MEM_PWR_STATE_MASK` and `APG_MEM_DEFAULT_LOW_POWER_STATE_MASK` are visible immediately after the range.

## Register API Groups

The chunk covers these generated register groups:

- DSCC3 display stream compression fields: `DSCC3_DSCC_PPS_CONFIG10` through `DSCC3_DSCC_PPS_CONFIG22`, DSCC memory power controls, squared-error counters, max absolute error counters, output/rate-buffer fullness counters, and test/debug index/data registers.
- DSC-local performance monitor block: `DC_PERFMON20_*` for perf counter control, state, monitor control, current-value/int/misc fields, and low/high counter words.
- DWB0 writeback top and color pipeline: `DWB_ENABLE_CLK_CTRL`, `DWB_MEM_PWR_CTRL`, frame capture window/source sizing, update/CRC controls, host-read/overflow/debug registers, and DWB color processing registers for gamut remap, OGAM LUT access, and RAM A/RAM B piecewise gamma regions.
- Writeback performance monitor block: `DC_PERFMON21_*`, same shape as `DC_PERFMON20_*`.
- DCHVM host-VM block: `DCHVM_CTRL0`, `DCHVM_CTRL1`, `DCHVM_CLK_CTRL`, `DCHVM_MEM_CTRL`, `DCHVM_RIOMMU_CTRL0`, and `DCHVM_RIOMMU_STAT0`.
- HPO DP stream encoder instance 0: `DP_STREAM_ENC0_*`, `APG5_*`, `DME5_*`, `VPG5_*`, and `DP_SYM32_ENC0_*`.
- HPO DP link/DPHY instance 0: `DP_LINK_ENC0_*` and `DP_DPHY_SYM320_DP_DPHY_SYM32_*`.
- Start of HPO DP stream encoder instance 1: `DP_STREAM_ENC1_*` and `APG6_*` fields through the partial `APG6_APG_MEM_PWR` definition.

## Control Flow

There is no runtime control flow in this header. Control flow enters indirectly through hardware object constructors and register helper calls:

- `dcn42_resource.c` includes this header and initializes shift/mask structs using list macros such as `DCN4_2_HPO_DP_STREAM_ENC_MASK_SH_LIST`, `DCN3_2_HPO_DP_LINK_ENC_MASK_SH_LIST`, `DWBC_COMMON_MASK_SH_LIST_DCN30`, `DCN31_VPG_MASK_SH_LIST`, and `DCN31_APG_MASK_SH_LIST`.
- HPO DP stream encoder code uses the stream and symbol encoder fields during enable/reset, stream selection, FIFO reset, MSA programming, SDP/GSP packet programming, audio setup, CRC, and hblank control.
- HPO DP link encoder code uses DPHY control/status, training-pattern, slot-allocation-table, and VC-rate fields for link bring-up, test pattern programming, and state reads.
- DWB code uses the DWB fields to configure frame capture, output formatting, CRC, overflow status, gamut remap coefficients, OGAM LUT writes, and RAM A/RAM B gamma programming.
- Hubbub/DCHVM code uses the DCHVM fields for host VM initialization, memory power state, clock gating, RIOMMU prefetch, and RIOMMU activity/status checks.
- DSC code uses `DSCC3_*` fields for DSC PPS programming and DSC status/debug accounting, but the register-list macro names in common DSC code omit the instance prefix and are bound through per-instance generated address/field tables.

## State Represented

The macros describe hardware state layout, not software-owned state. Important state categories in this slice include:

- DSC rate-control/PPS state: flatness QPs, RC model size, buffer thresholds, range min/max QPs, BPG offsets, memory power state, error counters, fullness counters, and debug bus selection.
- Performance monitor state: counter enable/reset, counter event selection, counter state machine state, overflow/interrupt bits, and low/high/current counter value fields for DSC and writeback perf monitors.
- DWB state: clock enables/gating status, memory power request/state, frame capture mode, window/source dimensions, update latching, CRC masks/results, overflow flags/counters, soft reset, debug selection, gamut remap matrix values, OGAM mode/current state, LUT index/data path, and gamma region parameters.
- DCHVM state: host VM init requests, clock gate modes/status, GPUVM return memory power, RIOMMU prefetch requests, power status, and RIOMMU active/done bits.
- HPO DP stream/link state: stream encoder clocks, input muxes, audio APG clock, FIFO reset/enable/status, symbol encoder resets/enables, video MSA and pixel format fields, SDP/GSP packet controls, metadata/audio packet controls, ALPM controls/status, DPHY reset/enable/mode/lane count, VC rate and SAT tables, eDP ASSR/config fields, test-pattern seeds/custom patterns, error status, and symbol counters.
- VPG/APG/DME state: generic packet access/data and status, GSP frame/immediate update controls, ISRC packet data, VPG/APG memory power controls, APG debug audio generation, and metadata engine control/status.

## Dependencies

This chunk depends on the paired generated register address header `dcn_4_2_0_offset.h`; the shift/mask constants here are useful only when matched with the corresponding `mm` register addresses and base indices. It also depends on the display register-helper layer that interprets the generated constants through field-list macros:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c` includes this header and binds the constants into per-block register/mask/shift structs.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.h` defines the DCN42 HPO DP stream/link register-list macros for the stream, DPHY, VPG, APG, and DME blocks.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.[ch]` and `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn42/dcn42_hpo_dp_link_encoder.c` use many of the HPO DP fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/` uses the DWB and DWB color-management fields through `DWBC_COMMON_*` tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.h` consumes the DCHVM shift/mask fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.h` shows the common DSC register-list shape for the DSCC PPS/error/fullness/debug fields.

## Risks

- Because this file is generated register ABI data, any incorrect mask or shift silently corrupts hardware register programming. Failures would show up as display bring-up issues, DSC compression artifacts, writeback failures, HPO DP link training problems, bad metadata/audio packet emission, or power-management regressions.
- The chunk contains many repeated instance-pattern fields (`DP_STREAM_ENC0` vs `DP_STREAM_ENC1`, `APG5`/`APG6`, `DME5`, `VPG5`). Copy/paste or generator instance-index drift is a specific risk, especially because DCN42 maps HPO DP instances to VPG/APG block numbers with offsets.
- Some registers contain write-one-to-clear or status-like fields by naming convention, such as overflow flags, reset-done bits, interrupt status, and `*_CLR` fields. Misusing generic `REG_UPDATE` sequences on these fields can accidentally clear or preserve sticky hardware state.
- ALPM, SAT/VC-rate, FIFO reset, and clock-control fields participate in hardware sequencing. Correct bit positions are necessary but not sufficient; callers must still preserve programming order and polling semantics.
- The reportable slice ends before the final two `APG6_APG_MEM_PWR` masks. A consumer reviewing only this chunk could miss that the register definition continues outside the requested line range.

## Unresolved Cross-Chunk References

- DSCC3 context before line 49915 contains `DSCC3_DSCC_PPS_CONFIG0` through `CONFIG9`, top-level DSCC control/status, and interrupt fields needed to understand the complete DSC PPS programming sequence.
- Lines after 52384 finish `APG6_APG_MEM_PWR` and then continue into `DME6_*` and `VPG6_*`, which are the matching metadata/video packet blocks for HPO DP stream encoder instance 1.
- The paired address definitions in `dcn_4_2_0_offset.h` are outside this chunk; they determine the actual MMIO locations and instance base-index calculations.
- Enum values for many fields are defined elsewhere, not in this header slice: examples include DP symbol encoder pixel encoding/depth values, DPHY mode/lane values, DWB output formats, DSC rate-control interpretation, APG/VPG packet type semantics, and DCHVM power-state meanings.
- Runtime sequencing is implemented outside this chunk in HPO DP stream/link encoder, DWB, hubbub, DSC, and resource-construction code. This chunk only reveals the bit layout those modules rely on.
