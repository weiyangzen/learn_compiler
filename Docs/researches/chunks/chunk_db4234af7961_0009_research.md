# Chunk Research: chunk_db4234af7961_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 20178-22686

## Scope

This chunk is a generated-style AMD DCN 3.2.1 register field mask header slice. It defines C preprocessor constants for display hardware register fields: `*_SHIFT` constants for bit positions and `*_MASK` constants for extracting or updating packed 32-bit MMIO register fields. There are no functions, structs, variables, includes, or executable C statements in this range.

The range starts in the middle of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`, continues through the remainder of the `MPCC_MCM2` MCM 1D LUT RAMA/RAMB tail, defines the full visible `MPCC_MCM3` MCM block, defines MPC output mux/denorm/output CSC fields, defines complete ABM0 and ABM1 blocks, and ends inside the beginning of the ABM2 luma-statistics block. Both the first and last registers are therefore cross-chunk continuations.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU Display Core register helpers. The consistent pattern is:

- `<REGISTER>__<FIELD>__SHIFT`: least-significant bit index for a field.
- `<REGISTER>__<FIELD>_MASK`: raw field mask, usually with an `L` suffix for 32-bit register constants.

Major groups visible in this chunk:

- Tail of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`, plus `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_10_11` through `32_33`: two PWL/exponential 1D LUT regions per register, each with LUT offset and number-of-segments fields.
- `MPCC_MCM2_MPCC_MCM_1DLUT_RAMB_*`: RAMB start controls, start slope/base controls, end controls, RGB offsets, regions `0_1` through `32_33`, and `MPCC_MCM2_MPCC_MCM_MEM_PWR_CTRL`.
- `addressBlock: dce_dc_mpc_mpcc_mcm3_dispdec`: a full MPCC MCM3 instance. It includes shaper control, shaper offsets/scales, shaper LUT index/data/write masks, shaper RAMA/RAMB start/end/region registers, 3D LUT mode/index/data/read-write controls/output normalization/output offsets, 1D LUT control/index/data/LUT control, 1D LUT RAMA/RAMB start/slope/base/end/offset/region registers, and `MPCC_MCM3_MPCC_MCM_MEM_PWR_CTRL`.
- `addressBlock: dce_dc_mpc_mpc_ocsc_dispdec`: MPC output-side mux, denormalization, and output CSC fields. This includes `MPC_OUT0` through `MPC_OUT3` mux and denorm controls, `MPC_OUT_CSC_COEF_FORMAT`, and output CSC mode/coefficient registers for OCSC instances 0-3.
- `addressBlock: dce_dc_opp_abm0_dispdec`: complete ABM0 backlight/ambient/histogram block, including PWM levels, ABM PWM control, BL update sampling, group-2 register lock/update controls, ABM processing enable/bypass, IPCSC coefficient selection, ACE slopes/offsets/thresholds, missed-frame status/clear fields, HGLS read-progress/missed-frame fields, histogram/luma-statistics controls and readback fields, histogram bin shift controls, histogram result registers 1-24, and master lock.
- `addressBlock: dce_dc_opp_abm1_dispdec`: same visible ABM register layout as ABM0 for instance 1, through `ABM1_DC_ABM1_BL_MASTER_LOCK`.
- `addressBlock: dce_dc_opp_abm2_dispdec`: beginning of ABM2, from BL PWM level/control and register-lock fields through ACE controls, HGLS read-progress, HG miscellaneous control, luma sum/min/max, and the `SHIFT` definitions for `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA`.

## Control Flow

There is no local control flow. These macros only describe bit layouts used by code elsewhere.

Expected consuming flow outside this chunk is:

1. Select a register address from the companion DCN 3.2.1 address header.
2. Use the matching `SHIFT` and `MASK` macros with AMDGPU/DC register helpers such as field packing, `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent MMIO helpers.
3. For MPCC MCM shaper/3DLUT/1DLUT paths, program mode/select controls, load LUT data through index/data/write-select fields, program PWL RAMA/RAMB region descriptors, then observe current-mode or memory-power state fields where relevant.
4. For MPC OCSC paths, select MPC output muxes, configure output rate/flow-control and denorm clamp fields, select CSC coefficient format/mode, then write A/B coefficient matrix pairs.
5. For ABM paths, set backlight and ambient/PWM levels, enable or bypass ABM processing, configure ACE and histogram/luma-statistics controls, coordinate double-buffered register locks and frame-start updates, and read histogram/luma/statistics result registers.

The chunk does not encode legal enum values, polling loops, lock sequencing, LUT programming order, write-one-to-clear behavior, reset values, or hardware access permissions.

## State And Data Effects

This header slice has no storage and mutates no state directly. It describes stateful hardware fields:

- MCM LUT fields control or expose MPCC color management state: shaper LUT mode/current mode, 3D LUT mode/size/current mode, 1D LUT mode/select/current status, LUT indices/data, RAM selection, write-enable masks, read selections, normalized output factors, per-channel offsets/scales, and PWL region layout.
- RAMA/RAMB region registers encode paired region descriptors. The common layout uses lower fields for even regions and upper fields for odd regions: LUT offset at bit 0 or 16 and segment count at bit 12 or 28.
- MCM memory power controls expose force, disable, low-power mode, and power-state fields for shaper, 3DLUT, and 1DLUT memories.
- MPC output mux registers select source/output routing and expose rate-control overflow/error acknowledgement, disable, rate-control enable, flow-control mode, and flow-control count fields.
- MPC denorm registers define per-channel clamp ranges and denorm mode.
- MPC OCSC registers define coefficient format and A/B coefficient matrices for four output CSC instances.
- ABM BL/PWM fields represent ambient light level, user level, target/current ABM level, final/min duty cycle, ABM enable, ambient-level use, automatic current-level update, automatic final-duty calculation, and step size.
- ABM group-lock and HGLS/ACE locks coordinate double-buffered register updates, frame-start selection, readback of buffered values, pending-update status, and ignore-master-lock behavior.
- ABM ACE fields hold offset/slope pairs, thresholds, missed-frame status and clear bits.
- ABM luma-statistics fields expose sum, min/max, filtered min/max, pixel count, threshold, and min/max pixel-count values.
- ABM histogram fields control sample rates, bin selection/format, bin shift flags/indexes, and 24 full-width histogram result registers.

Incorrect masks or shifts would surface only through consuming hardware programming paths. Likely symptoms include broken color LUT programming, corrupted output CSC coefficients, wrong MPC source selection, bad denorm clamps, incorrect memory power behavior, stale or missed ABM updates, wrong backlight/PWM behavior, or misleading histogram/luma statistics.

## Dependencies

- The only direct language dependency in this slice is the C preprocessor.
- These masks must be paired with register address macros from the companion DCN 3.2.1 generated address header, normally the matching `dcn_3_2_1_d.h`-style file.
- Consumers are AMDGPU Display Core register-access code that knows the appropriate hardware block instance and register address.
- Semantic correctness depends on AMD DCN 3.2.1 register metadata. This chunk records bit positions and masks only; it does not define reset defaults, legal field values, access types, lock protocols, or side effects.
- Repeated instance blocks are part of the contract: `MPCC_MCM2` and `MPCC_MCM3` should align structurally for shared MCM features, and `ABM0`, `ABM1`, and `ABM2` use the same internal `ABM1_*` field names under different instance prefixes.
- External driver code must match instance prefixes consistently with the corresponding MMIO addresses. A valid mask used with the wrong instance address can still program the wrong pipeline or ABM engine.

## Risks And Invariants

- The chunk is not self-contained. It begins after the `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9` comment and initial fields, and it ends before the `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA` masks and the rest of ABM2.
- Every `SHIFT` and `MASK` pair must agree. Most multi-field registers pack adjacent fields tightly, so one wrong mask can corrupt neighboring fields during read-modify-write updates.
- The repeated RAMA/RAMB region pattern is an important invariant: even region offset/segment fields occupy low bits and odd region offset/segment fields occupy high bits. Manual edits to one region pair but not its siblings are high risk.
- High-bit masks such as `0x80000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL` rely on consumers treating the values as 32-bit register masks. Regeneration or porting should preserve width and signedness assumptions used by existing register helper macros.
- Lock/update fields are only named here. The header does not distinguish read-only status, write-one-to-clear, double-buffered write, lock, or pending bits beyond naming convention.
- ABM instance names are potentially confusing: registers are prefixed `ABM0_`, `ABM1_`, or `ABM2_`, but many fields inside all three instances are named `ABM1_*`. Consumers must treat the outer register prefix as the hardware instance selector.
- The file appears generated from ASIC metadata. Hand-maintaining or reformatting definitions risks introducing silent hardware regressions without compiler diagnostics.

## Unresolved Cross-Chunk References

- The start of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`, including its comment and first two `SHIFT` lines, is before line 20178.
- Earlier `MPCC_MCM2` shaper, 3DLUT, 1DLUT control, and RAMA setup context is outside this chunk.
- `ABM2_DC_ABM1_LS_FILTERED_MIN_MAX_LUMA` is incomplete at line 22686; its mask definitions and the rest of the ABM2 luma/histogram/result block continue after this range.
- Register address definitions are outside this mask header slice, so this report cannot map fields to MMIO offsets.
- Driver usage sites are outside this chunk; they are needed to determine which fields are actively used by DCN 3.2.1 color management, MPC OCSC programming, output muxing, ABM backlight control, histogram collection, and power-management flows.
- Hardware metadata is outside this chunk; valid field values, reset defaults, access permissions, side effects, and required sequencing remain unresolved.
