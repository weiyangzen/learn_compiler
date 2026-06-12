# Chunk Research: chunk_8603ba93cff4_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 59002-61509

## Scope

This chunk is a generated C preprocessor slice from the DCN 3.1.4 shift/mask register-field header. It contains only `#define` constants and register-name comments; there are no functions, structs, enums, conditionals, include directives, or executable statements.

The range starts in the middle of `MPC_RMU0_SHAPER_RAMA_REGION_18_19`, continues through MPC RMU0/RMU1 shaper and 3DLUT field definitions, covers DC performance monitor instances 22 and 23, HPO HDMI AFMT/VPG/DME/HPO/DP stream mapper fields, and then enters OPP ABM blocks for ABM0 through ABM3. It ends in the middle of `ABM3_DC_ABM1_ACE_THRES_34`.

## APIs And Data Defined

- The public API surface is generated macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk has 2,119 `#define` lines: 1,060 shift constants and 1,059 mask constants. The one-count mismatch is caused by the requested line range ending before all masks for `ABM3_DC_ABM1_ACE_THRES_34`.
- Shift values identify bit positions inside 32-bit MMIO registers, commonly `0x0`, `0x8`, `0x10`, `0x1c`, `0x1f`, and nearby packed-field positions.
- Mask values identify the exact bitfield width and placement, for example full-register `0xFFFFFFFFL`, single-bit lock/status masks such as `0x80000000L`, and packed subfields such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

Major visible macro groups include:

- `MPC_RMU0_SHAPER_RAMA_REGION_18_19` tail and `MPC_RMU0_SHAPER_RAMA_REGION_20_21` through `32_33`, defining region LUT offsets and segment counts for RMU0 shaper RAM A.
- Complete `MPC_RMU0_SHAPER_RAMB_*` start/end/region definitions for RGB channels and region pairs `0_1` through `32_33`.
- `MPC_RMU0_3DLUT_*` controls for 3D LUT mode, index, data, 30-bit data, read/write control, normalization factor, and output offsets.
- `MPC_RMU1_SHAPER_*`, `MPC_RMU1_SHAPER_RAMA_*`, `MPC_RMU1_SHAPER_RAMB_*`, and `MPC_RMU1_3DLUT_*`, mirroring the RMU0 shaper/3DLUT field layout for RMU1.
- `DC_PERFMON22_*` and `DC_PERFMON23_*`, covering perf counter source selection, enable/clear/status bits, test/debug fields, and low/high counter value fields.
- `AFMT5_AFMT_*`, defining HDMI audio formatter packet, channel-status, CRC, ramp, infoframe, interrupt/status, source-control, and memory-power fields.
- `VPG9_VPG_*`, defining generic packet, GSP frame/immediate update, generic status, memory power, ISRC, and MPEG info packet fields.
- `DME9_DME_*`, defining DME enable, stream number, pixel encoding/depth, component depth, source select, memory power, and force-on controls.
- `HPO_TOP_*` and `DP_STREAM_MAPPER_CONTROL*`, defining HPO clock-gating/hardware-control fields and DP stream-link target fields.
- `ABM0_*`, `ABM1_*`, `ABM2_*`, and the beginning of `ABM3_*`, defining backlight PWM levels, ABM enable/update controls, ACE slope/threshold fields, histogram/luma-statistics sample/readout fields, and master/update locks.

## Control Flow

There is no runtime control flow in this chunk. The macros influence driver control flow indirectly when included by DCN 3.1.4 code and passed to register access helper macros.

The typical consuming flow is:

1. DCN 3.1.4 code includes this header with the matching offset header.
2. Register-list macros expand `SR`, `SRI`, `SF`, `ABM_SF`, `HWS_SF`, or related token-pasting helpers into register addresses plus field shift/mask tables.
3. Runtime helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT` use the generated shift/mask constants to pack or extract field values.
4. The resulting MMIO operations program hardware blocks such as MPC RMU shaper/3DLUT, HPO stream output, HDMI packet/audio formatting, performance counters, and ABM/backlight processing.

Incorrect constants here do not alter C branching directly, but they can make later branches observe wrong hardware state or program the wrong bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants are compile-time data for field packing and extraction in MMIO registers.
- Consumer-visible state includes RMU shaper LUT region layout, 3D LUT RAM selection/read/write/data state, display performance counter configuration/results, HDMI AFMT packet/audio/status state, VPG generic packet scheduling, DME stream format controls, HPO clock and IO enable state, DP stream mapper routing, and ABM/PWM/ACE/histogram/luma-statistics state.
- Several fields are synchronization or double-buffering controls, including lock bits, update-pending bits, missed-frame clear bits, readback double-buffer enables, frame-start update selectors, and master-lock ignore bits.
- Many ABM histogram and result registers are full 32-bit fields; consumers should treat those as hardware-produced statistics rather than normal writable configuration fields unless the relevant block documentation says otherwise.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` include `dcn_3_1_4_sh_mask.h` with the matching `dcn_3_1_4_offset.h`.
- The offset companion `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h` supplies register offsets/base indexes; this chunk supplies only bit positions and masks.
- MPC RMU shaper/3DLUT fields are consumed through MPC register field lists in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h` and implemented by MPC register-access code.
- ABM fields are consumed through ABM register and mask lists in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h` and ABM LCD programming code.
- HPO and DP stream mapper fields are consumed by HPO stream encoder and hardware sequencing code, including `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.*` and DCN resource/hwseq tables.
- The register access macro layer supplies the actual read/modify/write semantics; this header only provides constants used by that layer.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently update the wrong hardware bits while still compiling cleanly.
- Shift and mask pairs must remain aligned by exact macro name. Token-pasting consumers rely on names such as `MPC_RMU0_3DLUT_MODE__MPC_RMU_3DLUT_MODE__SHIFT` and the corresponding `_MASK`.
- Repeated instance blocks are intentionally near-identical. RMU0/RMU1 and ABM0/ABM1/ABM2/ABM3 must preserve instance prefixes even when field names inside the register use shared names such as `ABM1_*`.
- Packed shaper region registers have a regular two-region layout: lower region LUT offset at shift `0x0`, lower segment count at `0xc`, upper region LUT offset at `0x10`, and upper segment count at `0x1c`. Any deviation needs hardware-source justification.
- Lock/update fields at high bits, especially bit 31 masks, are risky because writing them in the wrong sequence can interact with double-buffered register updates or block-level master locks.
- Full-width result fields such as perf counter values, histogram bin results, and packet data should not be narrowed by generated tooling or typed wrappers.
- The requested chunk boundaries are not semantic boundaries. Local validators must account for the start and end partial registers before reporting missing pairs.

## Unresolved Cross-Chunk References

- Lines before 59002 contain the start of `MPC_RMU0_SHAPER_RAMA_REGION_18_19`, including its comment and shift definitions plus the first mask in that register group.
- Lines after 61509 contain the remaining masks for `ABM3_DC_ABM1_ACE_THRES_34`, followed by the rest of the ABM3 block and later generated register-field definitions.
- The matching offset macros, absolute MMIO base tables, and register-list definitions are outside this chunk, so absolute addresses cannot be resolved from this slice alone.
- Hardware access ordering, allowed field values, and read-versus-write restrictions are defined by consumers and hardware documentation outside this generated shift/mask slice.
- The generation source for this ASIC register database is not visible in the chunk, so apparent repetitions, naming asymmetries, and legacy field names should be treated as generated hardware contract unless cross-checked against that source.
