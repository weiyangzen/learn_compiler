# Chunk Research: chunk_d4db17e543cd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Line range: 5280-7855

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register offset header slice. It contains preprocessor constants only: no functions, structs, enums, storage, includes, loops, or branches. The practical API is a set of `reg...` register-offset macros and matching `reg..._BASE_IDX` macros consumed by AMD display register table initializers and register access helpers.

The chunk contains 2,384 `#define` entries: 1,192 register offset macros and 1,192 matching base-index macros. Every visible `_BASE_IDX` value in this range is `2`, so the line range is mapping display/OPP/OPTC registers into the same base index namespace while the hex literals identify the per-register offset.

The range starts inside `dce_dc_dpp1_dispdec_dpp_top_dispdec`, covers the rest of DPP1 plus complete DPP2 and DPP3 register-offset groups, then covers OPP/FMT/DPG/OPP pipe groups for instances 0-3, OPP top/DSCRM/perfmon groups, ODM0-ODM3, and the beginning of OTG0 timing registers.

## APIs And Register Surfaces

The exported API pattern is:

- `reg<block>_<REGISTER>`: numeric register offset, such as `0x0e3a` or `0x1b2a`.
- `reg<block>_<REGISTER>_BASE_IDX`: register base selector, consistently `2` in this chunk.

Major surfaces in this chunk:

- DPP1 tail at lines 5280-5285: the chunk begins after the DPP1 top block has already started. It includes `regDPP_TOP1_DPP_CRC_VAL_B_A`, `regDPP_TOP1_DPP_CRC_CTRL`, and `regDPP_TOP1_HOST_READ_CONTROL`.
- DPP1 CNVC/DSCL/CM/perfmon at lines 5288-5961:
  - `CNVC_CFG1` defines surface pixel format, format control, floating-point conversion bias/scale, color keyer registers, alpha LUT, pre-dealpha, pre-CSC matrix coefficients for two banks, coefficient format, pre-degamma, and pre-realpha.
  - `CNVC_CUR1` defines cursor0 control, two cursor colors, and cursor floating-point scale/bias.
  - `DSCL1` defines scaler coefficient RAM access, scaler mode/tap/2-tap controls, manual replication, horizontal and vertical luma/chroma scale ratios and init values, black color, update/autocal, overscan, OTG blanking inputs, recout/MPC sizing, line-buffer format/memory/v-counter state, DSCL memory power, and OBUF control/power.
  - `CM1` defines post-CSC, gamut remap, bias, gamma correction LUTs and RAM A/B regions, blending gamma LUTs and RAM A/B regions, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT/RAM regions, 3D LUT registers, and CM debug index/data.
  - `DC_PERFMON11` defines the DPP1 display perf counter control/state/value registers.
- DPP2 at lines 5964-6653: complete top/CNVC/DSCL/CM/perfmon groups for DPP instance 2. The register schema mirrors the visible complete DPP1 groups but uses `DPP_TOP2`, `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, `CM2`, and `DC_PERFMON12` names with offsets starting at the DPP2 base address comments.
- DPP3 at lines 6656-7345: complete top/CNVC/DSCL/CM/perfmon groups for DPP instance 3. The schema mirrors DPP2 with `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, `CM3`, and `DC_PERFMON13`.
- OPP instance blocks at lines 7348-7673:
  - `FMT0`-`FMT3` expose clamp component registers, dynamic expansion control, format control, bit-depth/dither seeds, clamp control, side-by-side stereo control, 420 memory control, and 422 control.
  - `DPG0`-`DPG3` expose display pattern generator control, ramp control, dimensions, RGB/YUV color values, offset segment, and status.
  - `OPPBUF0`-`OPPBUF3` expose OPP buffer control and 3D parameter registers.
  - `OPP_PIPE0`-`OPP_PIPE3` expose one pipe-control register per instance.
  - `OPP_PIPE_CRC0`-`OPP_PIPE_CRC3` expose CRC control, CRC mask, and three CRC result registers per instance.
- OPP shared blocks at lines 7676-7727:
  - `OPP_TOP` has clock and ABM control offsets.
  - `DSCRM0`-`DSCRM3` provide DSC forward configuration offsets with base addresses stepping by `0x4`.
  - `DC_PERFMON14` defines OPP-level display perf counter control/state/value registers.
- OPTC ODM blocks at lines 7730-7807: `ODM0`-`ODM3` expose OPTC input global control, data source select, data format control, bytes per pixel, width control, input clock control, memory config, and input spare register. The address-block comments show base addresses `0x0`, `0x40`, `0x80`, and `0xc0`.
- OTG0 start at lines 7810-7855: begins the OTG0 timing generator group with horizontal/vertical totals, blanking, sync A, timing control, variable total min/max/mid/control, v-total/vsync nominal interrupt status, trigger A/B controls and manual triggers, force-count-now, flow control, and stereo force-next-eye.

## Control Flow

There is no executable control flow in this header chunk. Runtime sequencing is external and inferred from register grouping:

- DPP setup code can program surface conversion (`CNVC`), scaling (`DSCL`), and color management (`CM`) before feeding OPP/OPTC blocks.
- Color pipeline programming has implicit ordering requirements outside this file: coefficient format and matrix registers must match the mode registers that enable pre-CSC, post-CSC, gamut remap, gamma correction, blending gamma, shaper LUTs, and 3D LUTs.
- LUT-style groups imply indexed access flows: software writes an index/control register, then reads or writes data registers for gamma/shaper/3D LUT contents.
- Scaler programming similarly depends on setting coefficient RAM tap select/data, ratios, initial phases, output sizes, and update controls in a coherent order.
- OPP/FMT/DPG/CRC groups are per-instance and normally follow DPP output selection in display pipe bring-up; CRC control/result registers are read after enabling or sampling the corresponding pipe CRC logic.
- ODM and OTG0 registers are timing/output-composition oriented. Runtime code outside the header decides how ODM data sources, input widths, and OTG timing are programmed for single-pipe, ODM-combine, variable refresh, stereo, trigger, or interrupt flows.

## State Model

The macros are stateless compile-time constants, but they describe mutable hardware state:

- DPP state: pixel format, conversion scales/biases, color keying, cursor colors, scaler ratios/phases, line-buffer configuration, DSCL/OBUF memory power, color matrices, LUT contents, 3D LUT contents, shaper state, HDR multiplier, CM memory power, and debug address/data.
- Perfmon state: `DC_PERFMON11`, `DC_PERFMON12`, `DC_PERFMON13`, and `DC_PERFMON14` describe counter control, counter state, current value, and high/low counter output registers for DPP1-3 and OPP-level monitoring.
- OPP state: output formatter clamp/dither/bit-depth behavior, display pattern generator test state, OPP buffer parameters, pipe control, and CRC masks/results.
- DSCRM state: DSC stream forwarding selection/configuration for instances 0-3.
- ODM state: OPTC input routing, format, width, clock, and memory settings.
- OTG0 state: timing totals, sync/blank positions, v-total control/status, trigger state, forced count sampling, flow control, and stereo eye selection.

All state lives in the GPU display hardware. This header fixes the numeric offsets that compiled driver code will use to address that hardware.

## Dependencies

- Companion field metadata lives in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`; this offset header provides addresses, while the shift/mask header provides bitfield positions and masks.
- DCN 3.1.4 DMUB code includes this file directly: `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` includes `dcn/dcn_3_1_4_offset.h` and `dcn/dcn_3_1_4_sh_mask.h`.
- DCN 3.1.4 display code under `sources/linux/drivers/gpu/drm/amd/display/dc/.../dcn314/` consumes the generated register namespace through register-list macros and hardware block constructors. Those consumers rely on exact macro spelling and on the offset/header pair staying synchronized.
- The `_BASE_IDX` values depend on AMD display register access helpers that combine a base index with a register offset. This chunk does not define those helpers.
- The address-block comments encode hardware block instance bases (`0x5ac`, `0xb58`, `0x1104`, OPP bases `0x0`/`0x168`/`0x2d0`/`0x438`, ODM bases `0x0`/`0x40`/`0x80`/`0xc0`), but the actual base-address table is outside this chunk.

## Risks And Maintenance Notes

- Generated-header ABI risk is high. A changed hex literal can silently redirect MMIO access while the code still compiles.
- Macro names are part of a token-concatenation API. Renaming, spelling cleanup, or changing instance numbers in names such as `regCM2_CM_3DLUT_DATA` or `regOPP_PIPE_CRC3_OPP_PIPE_CRC_RESULT2` would break register-list macros or select the wrong hardware block.
- The chunk starts mid-DPP_TOP1 and ends mid-OTG0. Treating either edge block as complete would misrepresent the file.
- Repeated DPP2/DPP3 and OPP0-OPP3 schemas are copy-sensitive. A single offset copied from the wrong instance would be difficult to detect without generated-register comparison or hardware testing.
- Intentional offset gaps exist, for example around formatter and OPP buffer groups. Consumers and validators should not infer dense register ranges from adjacent macro names.
- LUT and indexed-register groups have hidden sequencing requirements not represented by offsets alone. Correctness depends on external code using the matching shift/mask definitions and programming order.
- All visible `_BASE_IDX` values are `2`; if a future generated header changes base-index partitioning, consumers that assume a uniform base index for these blocks would need review.

## Unresolved Cross-Chunk References

- The `dce_dc_dpp1_dispdec_dpp_top_dispdec` block starts before line 5280. `DPP_CONTROL`, `DPP_SOFT_RESET`, and the first DPP1 CRC value register are outside this chunk.
- DPP0 and the earlier part of DPP1 are outside this range, so whole-file context is required to compare all DPP instances and confirm whether DPP0/DPP1/DPP2/DPP3 schemas are fully symmetric.
- OTG0 continues after line 7855 with OTG control, interlace, readback, status, counters, snapshot, stereo, and later timing-generator registers. This chunk only covers the beginning of OTG0.
- OPTC/OTG instances beyond ODM0-ODM3 and the rest of timing-generator/output blocks are outside this chunk.
- Bitfield semantics for every register named here are unresolved in this offset-only chunk and must be read from `dcn_3_1_4_sh_mask.h` or downstream hardware block code.
- Runtime users that decide programming order, locking, power gating, blanking constraints, CRC sampling, perfmon selection, and ODM/OTG topology are outside this header.
