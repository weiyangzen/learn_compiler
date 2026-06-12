# Chunk Research: chunk_cf1326e8c942_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 56479-59001

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register shift/mask header segment. It contains only C preprocessor constants and address-block/register comments. There are no functions, structs, variables, branches, loops, or executable statements in this range.

The range starts in the middle of `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21`, continues through the tail of `MPCC_OGAM0`, covers complete visible `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` output-gamma/gamut-remap macro blocks, then covers MPC configuration, MPC output mux/denorm/output CSC blocks for outputs 0-3, and begins the MPC RMU block through the first mask of `MPC_RMU0_SHAPER_RAMA_REGION_18_19`.

## APIs And Data Defined

The exported API is a large macro namespace for 32-bit register field packing:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the corresponding bit mask.

This slice defines 2,091 `#define` constants across 415 visible register names. Main groups are:

- `MPCC_OGAM0_*`: tail of output gamma RAMB region definitions for regions 20-33 plus gamut-remap coefficient format, gamut-remap mode/current fields, and A/B bank gamut-remap matrix coefficients.
- `MPCC_OGAM1_*`, `MPCC_OGAM2_*`, `MPCC_OGAM3_*`: repeated MPCC output gamma blocks containing OGAM control, LUT index/data/control, RAMA and RAMB start/end/offset/region fields for B/G/R channels, and gamut-remap coefficient/mode/matrix fields.
- `MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`, `MPC_CRC_*`, `MPC_PERFMON_EVENT_CTRL`, `MPC_BYPASS_BG_*`, `MPC_HOST_READ_CONTROL`, `MPC_DPP_PENDING_STATUS`, `MPC_PENDING_STATUS_MISC`, and `*_VUPDATE_LOCK_SET*`: MPC global control, reset, CRC, pending-status, bypass background, host-read, and vupdate-lock field constants.
- `MPC_DWB0_MUX`: mux and mux-status fields for DWB0.
- `MPC_OUT0_*` through `MPC_OUT3_*`: output mux/rate-control/flow-control fields, denorm clamp and mode fields, output CSC coefficient format, CSC mode/current fields, and A/B bank CSC matrix coefficients.
- `MPC_RMU_*` and `MPC_RMU0_SHAPER_*`: RMU mux/status and memory-power controls, RMU0 shaper mode/current fields, RGB shaper offsets/scales, LUT index/data/write-mask fields, and the start of RMU0 shaper RAMA piecewise-region programming.

Common packed-field layouts recur throughout the chunk: 16-bit coefficient pairs use low/high halfwords (`0x0000FFFFL` and `0xFFFF0000L`), piecewise region pairs use LUT offset at bits 0 and 16 plus segment counts at bits 12 and 28, and status/current mirrors are placed in higher bits such as `0x00000180L`, `0x00000200L`, or mux status nibbles.

## Control Flow

There is no software control flow in this chunk. The only ordering is the generated register-block ordering.

The implied runtime flow exists in external AMD display code that includes this header:

1. Select the matching DCN 3.1.4 register address from `dcn_3_1_4_offset.h`.
2. Use these shift/mask constants with register helper macros to compose, read, or update one field inside a 32-bit register value.
3. Program hardware blocks such as MPCC OGAM, MPC global state, output muxes, denorm clamps, output CSC matrices, or RMU shaper LUT/region state.
4. For double-buffered fields, compare requested fields with visible `*_CURRENT`, `*_STATUS`, pending-status, or vupdate-lock fields when driver code needs to observe hardware latch state.

The MPCC OGAM blocks imply a color-programming sequence around LUT RAM selection, LUT data writes, RAMA/RAMB piecewise region setup, and mode/select updates. The MPC output blocks imply routing/output setup followed by denorm and CSC programming. The RMU shaper block implies mux and memory-power setup before writing shaper offsets, scales, LUT data, and piecewise region metadata.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They affect the preprocessor namespace only.

When consumed by driver code, the constants describe mutable hardware state:

- MPCC output gamma state: mode/select, PWL disable, LUT addressing/data, host/read/debug controls, RAMA/RAMB start/end/slope/base/offset metadata, region LUT offsets, region segment counts, gamut-remap coefficient format, remap mode/current state, and A/B matrix coefficient banks.
- MPC global state: display clock gating control, soft reset bits for MPCC/SFR/SFT/global MPC, CRC enable/source/mode/lock/result state, perfmon enable, bypass background AR/GB color values, host read rate control, update-pending status for DPP/OPP/MPCC/DWB paths, and vupdate lock-set bits for four instances.
- MPC output state: output mux selection/status, rate-control overflow/error acknowledgement/disable/control, flow-control mode/count, denorm clamp ranges and mode, output CSC coefficient format, CSC mode/current state, and A/B bank output CSC matrix coefficients.
- RMU state: RMU0/RMU1 mux and status, memory power force/disable/state/low-power fields, RMU0 shaper LUT mode/current, RGB offset and scale values, shaper LUT index/data/write enables, and RAMA piecewise-region start/end/region metadata.

Several fields are likely read-only or status/current mirrors, while others are write controls or write-one-to-ack fields, but access permissions and side-effect semantics are not encoded in this header slice.

## Dependencies

This `_sh_mask` header depends on the companion DCN 3.1.4 offset header for actual register addresses:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

Runtime consumers depend on AMDGPU DC register helper macros and generated register tables that pair register names with these `__SHIFT` and `_MASK` symbols. Typical callers use helpers such as field set/get or read-modify-write wrappers rather than using the constants directly.

The semantic dependencies are the DCN 3.1.4 hardware register specification and the surrounding AMD display pipeline code. This chunk does not define valid enum values, reset values, access widths beyond the visible masks, power-domain requirements, sequencing constraints, or latch timing.

## Risks And Invariants

- The chunk boundaries are not register-block boundaries. Line 56479 omits the first two shift definitions for `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21`; line 59001 omits the remaining masks for `MPC_RMU0_SHAPER_RAMA_REGION_18_19`.
- Repeated instance blocks are intentional. `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` mirror the same OGAM/RAMA/RAMB/gamut-remap layout, and `MPC_OUT0` through `MPC_OUT3` mirror output mux/denorm/CSC layouts.
- Shift/mask pairing is mandatory. Mixing an instance number, RAM bank, color channel, coefficient bank, or field suffix can compile successfully while targeting the wrong hardware bits.
- Coefficient fields use signed-looking `L`-suffixed masks such as `0xFFFF0000L` and reset/control fields use high-bit masks such as `0x80000000L`; consumers should treat them as register bit patterns and avoid signed arithmetic assumptions.
- Current/status fields should not be assumed writable merely because they have masks in this header. The header does not distinguish control, status, clear-on-write, read-only, or latched fields.
- Piecewise region definitions are highly mechanical: each pair encodes two regions in one register with offset and segment-count fields. Any generated value drift would silently alter color/shaper LUT interpretation.
- Power and reset fields in `MPC_SOFT_RESET` and `MPC_RMU_MEM_PWR_CTRL` can affect active display hardware when written by consumers; this header gives no safe sequencing guidance.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21`, earlier RAMB regions, and the rest of the `MPCC_OGAM0` OGAM setup.
- Subsequent chunk is needed for the rest of `MPC_RMU0_SHAPER_RAMA_REGION_18_19`, later RMU0 shaper RAMA/RAMB regions, RMU1 shaper/3DLUT blocks if present, and the remainder of the file-level generated order.
- The companion `dcn_3_1_4_offset.h` file is required to map these field definitions to concrete register addresses.
- Driver source outside this header is required to identify which fields are actively used on DCN 3.1.4, which status bits need polling or acknowledgement, and which mode/current fields are double-buffered by hardware.
- Hardware documentation or register database input is required to verify legal field values, reset values, read/write permissions, and programming order for OGAM, MPC output CSC, vupdate locks, and RMU shaper memory power.
