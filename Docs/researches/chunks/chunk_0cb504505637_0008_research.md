# Chunk Research: chunk_0cb504505637_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 17544-20060

## Scope

This chunk is a generated-style AMD DCN 3.6.0 register shift/mask header slice. It contains only C preprocessor constants for register bit-field shifts and masks. There are no functions, structs, enums, executable statements, or local data objects.

The chunk starts in the middle of `CM3_CM_GAMCOR_RAMB_REGION_16_17` and ends in the middle of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29`, so both boundary registers are partial in this chunk.

## APIs and Register Surfaces

The exposed API is the macro namespace used by AMDGPU/DCN register access code. Field definitions follow the regular generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major register groups visible in this range:

- CM3 color-management tail: gamma-correction RAM B region descriptors for regions 16-33, HDR multiplier, gamma-correction memory power control/status, dealpha enable/blend control, coefficient format selection, CM test debug index/data, and CM3 DPP CRC R/G/B/A value registers.
- DPP3 top-level controls: DPP clock enables/gating controls, soft resets for CNVC/DSCL/CM/OBUF, DPP CRC control fields, and host read rate control.
- DPP3 performance monitor 14: perf counter control, secondary counter control, state, perfmon control/control2, interrupt/current-value misc fields, current value low, high counter, and low counter fields.
- MPCC0 through MPCC3 blender blocks: top/bottom stream selection, OPP selection, MPCC control bits, sideband/stereo/mode control, update-lock selection, top and bottom gains, movable CM location, background color components, memory power controls, and status fields.
- MPC global configuration: MPC clock controls, broad per-subblock soft reset controls, CRC controls and source selection, perfmon event control, bypass background color, host read control, DPP pending status, pending-status misc, vupdate lock set registers for sets 0-3, CRC results, and DWB0 mux selection.
- MPC performance monitor 15: the MPC-level counterpart to the DPP perfmon group, with perf counter control/state, perfmon control/control2, current-value interrupt misc, and low/high counter value fields.
- MPCC_OGAM0 and MPCC_OGAM1 output-gamma blocks: OGAM control, LUT index/data/control, RAM A and RAM B start/end/slope/base/offset controls for B/G/R channels, RAM A/B region descriptors for regions 0-33, gamut remap coefficient format/mode, and gamut remap coefficient pairs for matrices A and B.
- MPCC_OGAM2 output-gamma block: begins the same OGAM surface as instances 0 and 1, including control, LUT, RAM A regions 0-33, RAM B setup, RAM B regions 0-27, and the first field of RAM B region 28. The remainder of OGAM2 is outside this chunk.

## Control Flow

There is no executable control flow in this header range. The only ordering is textual grouping by generated register comments and `addressBlock` comments.

Runtime control flow is created by downstream C code that includes this header and uses these macros with register helpers. The implicit usage pattern is:

- Select a register field macro pair for a hardware block and instance.
- Shift a value using the `__SHIFT` macro.
- Mask or extract the value using the `_MASK` macro.
- Read, write, or update the actual MMIO register through AMDGPU/DCN register helper code and companion register offset definitions.

Writes to fields that look like reset, lock, power, CRC, LUT, or status/ack controls can have hardware side effects, but those side effects are not implemented in this chunk.

## State Model

This chunk describes hardware register layout rather than software-owned state.

- CM3 state covers gamma-correction RAM B segment layout, HDR multiplier format, memory power state, alpha handling, coefficient encoding, debug index/data access, and CRC readback values.
- DPP3 state covers clock gating, soft reset state, CRC collection configuration, host read pacing, and DPP perf counter/perfmon state.
- MPCC0-3 state covers blend tree routing, OPP association, alpha/mode behavior, sideband/stereo controls, update locking, gain values, movable color-management placement, background color, memory power state, and status.
- MPC global state covers display-pipe reset domains, CRC routing/results, pending update status, vupdate lock masks/sets, host read rate, DWB mux routing, and MPC-level performance monitoring.
- MPCC_OGAM state covers output gamma enable/mode, LUT addressing and write sequencing, RAM A/B piecewise curve descriptors, per-channel start/end/offset parameters, and gamut remap coefficient programming.

Repeated instance prefixes (`MPCC0`-`MPCC3`, `MPCC_OGAM0`-`MPCC_OGAM2`) indicate parallel hardware instances with nearly identical fields. Consumers usually map these macros through generated register tables or token-concatenating helper macros.

## Dependencies

Direct dependencies are preprocessor-level only:

- Register addresses are not present here; consumers need companion generated offset headers for DCN 3.6.0.
- The macro names must stay synchronized with AMDGPU/DCN register helper code that refers to register and field tokens by name.
- Numeric field meanings depend on AMD DCN hardware documentation and generated register specifications. This chunk provides bit positions and masks, not reset values or legal value enums.
- Runtime behavior depends on AMDGPU display code that includes this header and uses helpers such as register read/modify/write macros.

Visible address blocks in this chunk are:

- `dce_dc_dpp3_dispdec_dpp_top_dispdec`
- `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_mpc_mpcc0_dispdec`
- `dce_dc_mpc_mpcc1_dispdec`
- `dce_dc_mpc_mpcc2_dispdec`
- `dce_dc_mpc_mpcc3_dispdec`
- `dce_dc_mpc_mpc_cfg_dispdec`
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_mpc_mpcc_ogam0_dispdec`
- `dce_dc_mpc_mpcc_ogam1_dispdec`
- `dce_dc_mpc_mpcc_ogam2_dispdec`

## Risks and Edge Cases

- The chunk begins after the comment and first shift definitions for `CM3_CM_GAMCOR_RAMB_REGION_16_17`; local analysis only sees the final shift/mask fields for region 17 and masks for regions 16-17.
- The chunk ends after only `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29__MPCC_OGAM_RAMB_EXP_REGION28_LUT_OFFSET__SHIFT`, so the rest of that register and subsequent OGAM2 gamut-remap fields are unresolved here.
- The macros are highly regular and generated. Manual changes can break token-concatenation users even if a replacement value looks numerically valid.
- Many masks describe control fields with direct display hardware impact: soft resets, clock gating, memory power force/disable, update locks, LUT control, CRC controls, and pending/status fields. Downstream misuse can change live display behavior.
- RAM A/B region descriptors encode two regions per register with repeated offsets: region N LUT offset at shift `0x0`, region N segment count at `0xc`, region N+1 LUT offset at `0x10`, and region N+1 segment count at `0x1c`. Off-by-one table mappings are easy when moving between region pairs.
- Per-channel OGAM registers repeat B/G/R fields with matching masks; copy/paste mistakes can route blue, green, or red channel programming to the wrong register.
- Perfmon fields include event selection, increment/run-enable modes, interrupt enables/status-like state, and counter values. Correct interpretation requires the perfmon programming model outside this header.

## Unresolved Cross-Chunk References

- Earlier `CM3_CM_GAMCOR_RAMB_REGION_*` RAM B regions, RAM A definitions, CM3 register comments, and the beginning of `CM3_CM_GAMCOR_RAMB_REGION_16_17` are in previous chunks.
- Register address definitions for all fields in this range must be resolved from companion DCN 3.6.0 offset headers.
- Runtime users of DPP3, MPC, MPCC, and MPCC_OGAM macros are outside this chunk; this slice does not show how instances are selected or programmed.
- `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29` continues after line 20060, and OGAM2 regions 30-33 plus OGAM2 gamut remap coefficient format/mode and coefficient matrices are outside this chunk.
- Additional MPCC_OGAM instances, if present after OGAM2, are outside this range and cannot be confirmed from this chunk alone.
