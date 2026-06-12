# Chunk Research: chunk_237fe35152f6_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Line range: 12614-15152

## Scope And Purpose

This chunk is a generated DCN 4.1.0 ASIC register bitfield header slice. It exports C preprocessor constants, not functions or executable control flow. Each register field is represented by a `__SHIFT` constant and a matching `_MASK` constant, forming the bitfield contract used by AMDGPU display code to compose and decode memory-mapped register values.

The visible range starts at the tail of `CNVC_CFG1_PRE_REALPHA`, then covers display pipe 1 cursor/color/scaler/color-management/top controls, starts display pipe 2 converter/cursor/scaler/color-management controls, and ends mid-register at `CM2_CM_GAMCOR_RAMA_REGION_18_19`.

## API Surface

The chunk's public API is the macro namespace emitted by the register generator. Important exported families are:

- `CNVC_CFG1_PRE_REALPHA__*` at lines 12614-12616. This is only the tail of the previous converter block, exposing pre-realpha enable and alpha-blend enable masks/shifts for pipe 1.
- `CM_CUR1_*` at lines 12619-12717. These define pipe 1 cursor control, cursor palette colors, floating-point scale/bias, cursor matrix mode/current state/format, and two banks of cursor matrix coefficients.
- `DSCL1_*` at lines 12720-13353. These define pipe 1 display scaler controls: coefficient RAM selection/data, scaler mode, tap counts, 2-tap hardcoded/sharpness controls, manual replication, horizontal/vertical luma and chroma ratios and initial phases, black color, update/autocal, overscan, OTG blank windows, RECOUT/MPC sizes, line-buffer data/memory controls, memory power/status controls, output buffer controls, EASF controls, sharpen controls, and sharpen delta LUT memory controls.
- `CM1_*` at lines 13356-13922. These define pipe 1 color-management controls: CM enable, post-CSC control, post-CSC coefficient banks A/B, output bias fields, gamma correction control/LUT index/data/control, gamma RAM A and RAM B start/end/offset/region fields, HDR multiplier, memory power/status, dealpha, and coefficient format.
- `DPP_TOP1_*` at lines 13924-13989. These define pipe 1 DPP top-level control, soft reset, CRC value/control, and host read control.
- `CNVC_CFG2_*` at lines 13992-14157. These start display pipe 2 converter format and pre-processing field definitions, including surface pixel format, format control, FP bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix banks, coefficient format, pre-degamma, and pre-realpha.
- `CM_CUR2_*` at lines 14160-14258. These mirror the pipe 1 cursor macros for display pipe 2.
- `DSCL2_*` at lines 14261-14894. These mirror the pipe 1 scaler, EASF, sharpen, and scaler-memory macros for display pipe 2.
- `CM2_*` at lines 14897-15152. These start the pipe 2 color-management block, including CM control, post-CSC coefficients, biases, gamma correction control/LUT access, and the beginning of gamma RAM A region programming. The block is incomplete at the chunk end.

These macros are designed to be consumed with the matching offset header, `dcn_4_1_0_offset.h`, where `reg...` symbols provide register addresses and base-index values. The shift/mask symbols alone do not identify register addresses.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows hardware address-block order:

1. Finish `CNVC_CFG1_PRE_REALPHA`.
2. Define DPP1 cursor bitfields in `dcn_dcec_dpp1_dispdec_cm_cur_dispdec`.
3. Define DPP1 scaler and image-sharpening bitfields in `dcn_dcec_dpp1_dispdec_dscl_dispdec`.
4. Define DPP1 color-management bitfields in `dcn_dcec_dpp1_dispdec_cm_dispdec`.
5. Define DPP1 top-level control/CRC fields.
6. Begin DPP2 converter, cursor, scaler, and color-management bitfields.

Runtime sequencing is imposed by consumers such as `REG_SET`, `REG_UPDATE`, and `REG_GET` call sites in the display driver. For example, scaler coefficient programming uses `SCL_COEF_RAM_TAP_SELECT` and `SCL_COEF_RAM_TAP_DATA`; gamma programming switches/selects LUT RAM via `CM_GAMCOR_CONTROL`, addresses `CM_GAMCOR_LUT_INDEX`, writes `CM_GAMCOR_LUT_DATA`, and configures RAM region metadata. This header provides only the bit positions that make those operations possible.

## State Model

The chunk encodes hardware register state layout:

- Cursor state includes enable, mode, pixel inversion, ROM cursor enable, alpha modulation, update-pending status, palette colors, FP scale/bias, matrix mode/current state, coefficient format, and banked matrix coefficients.
- Scaler state includes coefficient RAM bank/phase/filter selection, tap counts, luma/chroma scale ratios and initial phases, boundary/replication behavior, RECOUT/MPC geometry, line-buffer format/depth/power state, scaler memory power gates, output buffer power, EASF mode and coefficients, and image-sharpen controls.
- Color-management state includes CM enable, post-CSC mode and banked coefficients, biases, gamma correction active/current mode and selected RAM, LUT host/read/write controls, gamma region descriptors, HDR multiplier, memory power controls/status, and dealpha/coefficient-format controls.
- Top-level DPP state includes DPP disable/clock enable, soft reset, CRC capture values and mode, and host read control.

Several fields expose double-buffering or current-state readback semantics: `CUR0_MATRIX_MODE_CURRENT`, `SCL_COEF_RAM_SELECT_CURRENT`, `CM_GAMCOR_MODE_CURRENT`, `CM_GAMCOR_SELECT_CURRENT`, and LUT/RAM A/B naming indicate hardware-managed active versus staged configuration. Misusing write-side fields without observing current/readback fields can create frame-boundary or bank-selection hazards.

## Dependencies And Consumers

This header is included by DCN401 modules such as:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.h`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.h`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_dscl.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_cm.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`

The key integration pattern is that resource and DPP headers build register tables with macros such as `SRI_ARR(...)` for addresses and `TF_SF(...)` for masks/shifts. Those tables normalize per-instance register names like `DSCL1_SCL_MODE` or `CM2_CM_GAMCOR_CONTROL` into generic logical fields used by DCN DPP code. Runtime code then uses `REG_SET`, `REG_SET_N`, `REG_UPDATE`, and `REG_GET` helpers against those tables.

This chunk also depends structurally on generated naming consistency across register instances. Pipe 1 and pipe 2 blocks are expected to mirror pipe 0 declarations visible in earlier chunks because DCN401 table macros often instantiate fields from `...0...` names and expand them by instance id. Any mismatch in this header can break table generation or cause incorrect per-pipe register access.

## Risks

- Bitfield constants are hardware ABI. An incorrect mask or shift silently writes the wrong bits in MMIO registers, which can produce display corruption, hangs, failed power gating, or incorrect color/scaler output.
- Several masks use the upper half or high bit of a 32-bit register, such as `0xFFFF0000L`, `0x80000000L`, and `0x70000000L`. Consumers must keep these values in unsigned 32-bit arithmetic paths; signed interpretation or truncation would be risky.
- The generated `L` suffix is part of the existing style. Portability depends on consumer macros casting appropriately when `long` width differs between compilation targets.
- Register families are duplicated across pipe instances. Copy/paste or generator alignment errors are hard to detect by compilation because all symbols are valid macros; behavioral validation needs hardware register documentation or cross-generation comparison.
- Memory power controls such as `DSCL*_DSCL_MEM_PWR_CTRL`, `DSCL*_ISHARP_DELTA_LUT_MEM_PWR_CTRL`, and `CM*_CM_MEM_PWR_CTRL` are especially sensitive. Incorrect force/disable sequencing can make later LUT or scaler writes ineffective.
- Gamma LUT programming is banked and stateful. `CM*_CM_GAMCOR_SELECT`, `*_CURRENT`, `LUT_INDEX`, `LUT_DATA`, and RAMA/RAMB region fields must agree with driver-side RAM selection logic.
- This chunk cuts off during the `CM2_CM_GAMCOR_RAMA_REGION_18_19` register, so a report or merge that treats this chunk as a complete CM2 block would miss later RAMA/RAMB and trailing CM2 fields.

## Unresolved Cross-Chunk References

- The first three lines are the tail of `CNVC_CFG1_PRE_REALPHA`; the register comment and `PRE_REALPHA_EN__SHIFT` are in the previous chunk.
- The matching pipe 0 definitions are outside this line range. They are needed to understand how DCN401 generic DPP table macros instantiate arrays and how per-pipe macros are expected to mirror each other.
- The full `CM2_CM_GAMCOR_RAMA_REGION_18_19` register and the remainder of the `CM2` color-management block continue in the next chunk.
- Address definitions in `dcn_4_1_0_offset.h` are outside this chunk and are required to map these bitfields to MMIO addresses.
- Enum value meanings for fields such as `DSCL_MODE`, `SCL_COEF_RAM_FILTER_TYPE`, `CM_GAMCOR_MODE`, `CUR0_MATRIX_MODE`, EASF modes, and ISHARP modes are not defined here. They are likely in shared SOC/DCN enum headers or display driver constants.
- Runtime sequencing and locking for register writes are defined in consumers under `drivers/gpu/drm/amd/display/dc/dpp/dcn401/` and shared DCN DPP code, not in this generated header.
