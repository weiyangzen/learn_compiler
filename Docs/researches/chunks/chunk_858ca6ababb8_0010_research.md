# Chunk Research: chunk_858ca6ababb8_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 22468-24989

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header segment. It contains C preprocessor constants only; there are no functions, structs, runtime branches, or local data objects. The constants describe bit offsets (`__SHIFT`) and bit masks (`_MASK`) for DC performance-monitor registers, MPC/MPCC compositor control registers, MPC CRC/update-lock/status registers, and MPCC output gamma/gamut-remap register blocks.

The chunk starts in the middle of `DC_PERFMON14_PERFMON_CNTL`, after the `PERFMON_STATE` and `PERFMON_RPT_COUNT` mask definitions in the previous chunk. It ends in the middle of `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19`, after only the first two shift fields for region 18/19 are visible.

## APIs and Constants

The exposed API surface is the generated macro set consumed by AMDGPU/DCN register access helpers. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` for zero-based bit position.
- `<REGISTER>__<FIELD>_MASK` for the field mask, usually with a 32-bit hexadecimal value and `L` suffix.

Major macro groups in this chunk:

- `DC_PERFMON14` tail:
  - Finishes high-bit count-off interrupt masks from `PERFMON_CNTL`.
  - Defines `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
  - Covers count-off interrupt type, clock enable, run-enable start/stop selectors, eight interrupt status/ack bits, counter-value high/low fields, and read selector bits.

- `MPCC0` through `MPCC3` under `dce_dc_mpc_mpcc<N>_dispdec`:
  - Top/bottom input selection and OPP routing: `MPCC_TOP_SEL`, `MPCC_BOT_SEL`, `MPCC_OPP_ID`.
  - Blending and background control: `MPCC_MODE`, alpha blend mode, alpha premultiplication mode, active-overlap-only, background BPC, bottom gain mode, global alpha, and global gain.
  - stereo/SM control: enable, mode, frame/field alternation, forced next-frame/top polarity, and current frame polarity.
  - Update locking, top/bottom gain, background RGB/YCbCr component values, OGAM memory power controls, and MPCC idle/busy/disabled status.

- MPC global configuration under `dce_dc_mpc_mpc_cfg_dispdec`:
  - `MPC_CLOCK_CONTROL` display clock gate/test clock fields.
  - `MPC_SOFT_RESET` bits for MPCC0..3, SFR0..3, SFT0..3, and whole-MPC reset.
  - `MPC_CRC_CTRL`, `MPC_CRC_SEL_CONTROL`, and CRC result registers for alpha/red, green/blue, and C components.
  - `MPC_PERFMON_EVENT_CTRL`, bypass background color registers, host read rate control, DPP pending-status bits, miscellaneous OPP/MPCC/DWB pending-status bits, vupdate lock-set bits for sets 0..3, and `MPC_DWB0_MUX`.

- Complete `DC_PERFMON15` block under `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`:
  - `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, and `PERFCOUNTER_STATE` cover event selection, counted value selection, increment mode, hardware stop/count-off/run/interrupt controls, active status, selector fields, and per-counter state for counters 0..7.
  - `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` mirror the perfmon control/readback pattern also seen for `DC_PERFMON14`.

- `MPCC_OGAM0`, `MPCC_OGAM1`, and `MPCC_OGAM2` under `dce_dc_mpc_mpcc_ogam<N>_dispdec`:
  - OGAM control: mode, LUT bank/select, PWL disable, and current mode/select readback.
  - LUT programming: 9-bit index, 18-bit data, color write mask, read color select/debug, host select, and config mode.
  - RAMA and RAMB piecewise-linear region programming for B/G/R channels:
    - start control, start slope, start base, end base, end/slope pairs, per-channel offsets, and region-pair registers `0_1` through `32_33`.
    - Region-pair fields use a repeated layout: low-region LUT offset, low-region segment count, high-region LUT offset, high-region segment count.
  - Gamut remap controls:
    - coefficient format, remap mode, and matrix coefficient pairs `C11_C12` through `C33_C34` for coefficient banks A and B.

- Partial `MPCC_OGAM3` block:
  - Complete control, LUT index/data/control, RAMA start/slope/base/end/offset, and RAMA region-pair definitions through `RAMA_REGION_16_17`.
  - Starts `RAMA_REGION_18_19` but only includes `REGION18_LUT_OFFSET__SHIFT` and `REGION18_NUM_SEGMENTS__SHIFT` before the chunk boundary.

## Control Flow

There is no executable control flow in this chunk. The file order is generated declaration order:

1. Complete the visible tail of `DC_PERFMON14` perfmon read/control fields.
2. Define four repeated MPCC compositor blocks for MPCC0 through MPCC3.
3. Define global MPC control, reset, CRC, pending-status, update-lock, and DWB mux fields.
4. Define a complete `DC_PERFMON15` performance-monitor block.
5. Define repeated OGAM/gamut-remap blocks for MPCC OGAM instances 0, 1, and 2.
6. Begin the same OGAM pattern for instance 3 and stop partway through RAMA region-pair definitions.

Runtime behavior is indirect. Driver code includes this header and uses the masks/shifts with register address macros and register read/write helpers to pack fields into MMIO or indirect register values.

## State Model

The macros describe hardware register state rather than software-owned state.

- `DC_PERFMON14` and `DC_PERFMON15` define performance counter configuration, start/stop conditions, interrupt status/ack bits, counter high/low readback fields, and per-counter state selectors.
- `MPCC0..3` define compositor pipeline state: selected top/bottom sources, target OPP, blend mode, alpha/gain values, background color, stereo/multiplane state machine fields, update lock source/status, OGAM memory power controls, and busy/idle/disabled status.
- MPC global registers define clock gating/test clock state, reset request bits, CRC capture enable/source/result state, background bypass color, pending update status for DPP/OPP/MPCC/DWB units, and vupdate lock-set state.
- `MPCC_OGAM0..3` define output gamma state: active/configured OGAM mode, LUT addressing/data, RAMA/RAMB PWL segment topology, per-channel start/end/slope/base/offset coefficients, and gamut remap matrix coefficients for banks A/B.

This header does not allocate, cache, validate, or mutate these states. It only provides bit-level constants for other code that owns sequencing and hardware access.

## Dependencies

Visible dependencies are generated-header conventions and matching register definitions elsewhere:

- Consumers need companion offset/address macros for the same register names, likely from the corresponding DCN 3.1.2 offset header.
- AMD display code uses generated `SF(...)`-style register-field tables in MPC implementations; the macros in this chunk are the field metadata half of that API.
- The address block comments (`dce_dc_mpc_mpcc0_dispdec`, `dce_dc_mpc_mpc_cfg_dispdec`, `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, `dce_dc_mpc_mpcc_ogam<N>_dispdec`) identify hardware blocks but are comments only.
- Repeated MPCC and OGAM instances are represented by macro-name replication, not C arrays, loops, or typed structures in this file.

There are no local includes, function calls, type references, or helper macro definitions in this line range.

## Risks and Invariants

- Boundary incompleteness: the first visible lines are only the final masks of `DC_PERFMON14_PERFMON_CNTL`; its field shifts and low masks are in the previous chunk. The final visible register, `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19`, is incomplete and must be continued in the next chunk.
- Mask/shift pairs are a hardware ABI. Any numeric drift changes register packing and can break display composition, color programming, CRC capture, or performance monitoring.
- The repeated MPCC and OGAM blocks depend on copy-generation consistency across instance numbers. `MPCC0..3` and `MPCC_OGAM0..2` appear structurally identical within their families, while `MPCC_OGAM3` is only partially present here.
- Several fields intentionally produce names ending in `MASK_MASK`, such as `MPC_CRC_SEL_CONTROL__MPC_CRC_MASK_MASK` and `MPCC_OGAM<N>_MPCC_OGAM_LUT_CONTROL__MPCC_OGAM_LUT_WRITE_COLOR_MASK_MASK`, because the hardware field itself is named `...MASK`.
- High-bit masks such as `0x80000000L`, `0xE0000000L`, and `0xFFFF0000L` rely on normal Linux register-mask handling; manual consumers should avoid signed arithmetic assumptions.
- Reset, interrupt-ack, lock, and memory-power fields likely have side effects when written. This chunk cannot distinguish read-only, write-one-to-clear, latch, or self-clearing behavior; that is determined by hardware documentation and driver access sequences outside the header.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `DC_PERFMON14_PERFMON_CNTL` and likely the earlier `DC_PERFMON14_PERFCOUNTER_*` definitions in the same address block.
- Next chunk: needed to complete `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19`, the remaining `MPCC_OGAM3` RAMA/RAMB region definitions, and its gamut-remap fields.
- Companion offset/address headers are required to map these field masks to actual register offsets and base indices.
- Driver-side MPC/MPCC/OGAM and perfmon users are outside this generated segment, so active usage, sequencing constraints, reset timing, lock ordering, and read/write permissions remain cross-file questions.
