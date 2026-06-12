# Chunk Research: chunk_22a58dd242d1_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 42035-44551

## Scope

This chunk is a generated-style AMD DCN 3.0.1 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, variables, executable statements, loops, or branches.

The range starts mid-register with the remaining mask for `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`, then completes the visible `MPCC_OGAM3` output-gamma RAM A/RAM B and gamut-remap field macros. It continues through MPC config, output color-space conversion, RMU shaper/3DLUT, DC perfmon counter, ABM0 backlight/histogram, and the beginning of ABM1 backlight/histogram definitions. The chunk ends inside `ABM1_DC_ABM1_HG_MISC_CTRL`, before that register's remaining masks.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,111 macros across 389 visible register names. The address-block comments visible in the chunk are:

- `dce_dc_mpc_mpc_cfg_dispdec`
- `dce_dc_mpc_mpc_ocsc_dispdec`
- `dce_dc_mpc_mpc_rmu_dispdec`
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_opp_abm0_dispdec`
- `dce_dc_opp_abm1_dispdec`

The `MPCC_OGAM3` section exposes output gamma RAM A and RAM B field layouts: per-channel start slope/base/end/offset fields and paired exp-region registers from regions 0-33. Region registers use a repeated layout: low region LUT offset at shift 0, low region segment count at shift 12, high region LUT offset at shift 16, and high region segment count at shift 28. The same section defines gamut-remap coefficient format/mode and A/B matrix coefficient pairs `C11` through `C34`.

The MPC config section defines clock gate/test-clock controls, MPCC/SFR/SFT/MPC soft-reset bits, CRC enable/source/result fields, perfmon event enable, bypass background color, host-read throttling, DPP/OPP/MPCC/DWB pending status bits, VUPDATE lock-set bits for sets 0-3, and the DWB0 mux selector/status fields.

The MPC OCSC section covers output muxes 0-3, denorm clamp/mode fields for R/Cr, G/Y, and B/Cb, common output CSC coefficient-format bits, and per-output CSC mode plus A/B coefficient matrix pairs for outputs 0-3.

The MPC RMU section covers RMU0/RMU1 mux state, memory-power control, shaper mode/offset/scale/LUT access, shaper RAM A/B start/end/region maps, and 3DLUT mode/index/data/read-write/output-normalization/output-offset fields for both RMU instances.

The DC perfmon section covers `DC_PERFMON21` counter configuration, counter state, perfmon control, interrupt status/ack, current values, and high/low readback registers.

The ABM sections cover ABM0 completely through histogram result registers and master lock, then ABM1 from PWM/backlight level controls through part of histogram miscellaneous control. Visible ABM fields include ambient/user/target/current/final/minimum PWM levels, PWM ABM enable bits and step size, sample-rate counters, group-2 register locks, ABM enable/bypass, IPCSC coefficient selection, read-progress/missed-frame bits, histogram/luma statistics fields, bin shift/index fields, and histogram result registers.

## Control Flow

There is no software control flow in this chunk. Runtime control flow exists only in code that includes this header and uses these constants to pack or extract register fields.

The implied hardware programming flow is:

1. Select the matching DCN 3.0.1 register offset from the companion address/offset header.
2. Use this header's `__SHIFT` and `_MASK` macros to place field values into a 32-bit register word or extract them from a readback value.
3. Perform read, write, or read-modify-write operations through AMDGPU display register helpers.
4. For repeated instances, select the correct output/RMU/ABM/region/channel macro rather than relying on identical bit positions alone.

Several visible register groups imply sequencing constraints in consumers even though none are encoded here: update-lock bits around ABM/PWM/HGLS state, CRC update locks and pending bits, RMU LUT index/data/write-enable sequences, 3DLUT index/data/read-write selection, soft resets, memory-power state changes, and perfmon interrupt ack/status handling.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They only populate the C preprocessor namespace with numeric constants.

When consumed by driver code, these fields represent hardware state including:

- MPCC output-gamma RAM shape, region, offset, and gamut-remap matrix state.
- MPC clocking, reset, CRC, mux, background, pending-update, VUPDATE lock, and DWB routing state.
- Output denorm clamp and CSC mode/matrix state for four output paths.
- RMU mux, memory power, shaper LUT/RAM, and 3DLUT programming/readback state for RMU0 and RMU1.
- DC perfmon counter selection, run/stop modes, state, interrupt status/ack, and counter values.
- ABM backlight PWM levels, automated update behavior, register locks, ambient/backlight/histogram/luma readback, sample rates, and master-lock state.

Many registers contain multiple packed fields inside one 32-bit word. Consumers must preserve unrelated bits during read-modify-write unless a hardware-specific sequence explicitly allows full-register writes. Full-width masks such as `0xFFFFFFFFL` on perfmon values, luma sums, histogram bin flags, and histogram result registers represent whole-register payloads or readbacks, not necessarily free-form write permission.

## Dependencies

This header depends on the matching DCN 3.0.1 register offset/address header for MMIO addresses and instance layout. The macros here describe only bit positions and masks; they do not provide register addresses, reset values, access permissions, legal enumerations, timing requirements, polling conditions, or lock/update semantics.

Runtime consumers are AMDGPU DCN display code and register-helper macros that combine field values with masks and shifts, commonly through `REG_SET_FIELD`-style helpers or generated accessors. The meaningful call sites are likely color-management programming, MPC mux/CSC setup, RMU shaper and 3DLUT programming, CRC/perfmon diagnostics, ABM/backlight control, and histogram/luma statistic collection.

The file is generated data. The semantic source of truth for legal values, reserved-bit treatment, read-only/write-one-to-clear behavior, sequencing, and power-domain requirements must come from the hardware register database/specification and surrounding DCN driver code.

## Risks And Invariants

- Boundary incompleteness: line 42035 is only a mask for `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`; its comment and shifts are in the previous chunk. Line 44551 ends before the remaining masks for `ABM1_DC_ABM1_HG_MISC_CTRL`.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must come from the same register instance, output, channel, RAM bank, RMU, or ABM block.
- Repetition is intentional. OGAM RAM A/B regions, RMU0/RMU1 shaper regions, MPC_OUT0-3 CSC matrices, and ABM0/ABM1 blocks use highly regular layouts. Mechanical edits should preserve those patterns unless checked against the register database.
- Generated-header errors compile cleanly. An incorrect mask or shift can silently corrupt color transforms, gamma LUT programming, mux routing, diagnostics, backlight control, or histogram collection.
- Status and ack fields share registers in several blocks. Consumers must distinguish readback/status bits from clear/ack or control bits using external register semantics.
- Lock/update fields such as CRC update lock, VUPDATE lock sets, ABM group locks, HGLS locks, and master locks imply ordering requirements not documented by these macros.
- High-bit masks using `0x80000000L`, `0xE0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL` rely on 32-bit register semantics. Consumers should avoid signedness or widening surprises when composing values.
- Reserved, status, and full-width payload fields should not be assumed writable just because a mask is present.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the beginning of `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`, including its comment and shift macros before the mask at line 42035.
- Earlier chunks are needed for the start of the `MPCC_OGAM3` register block and any file-level include guards, licensing, generated aliases, or address-block context before this line window.
- Next chunk is needed for the rest of `ABM1_DC_ABM1_HG_MISC_CTRL`, including the masks after `ABM1_HGLS_IGNORE_MASTER_LOCK_EN_MASK`.
- Later chunks are needed for the rest of the ABM1 luma statistics, sample-rate, histogram bin/result, lock, and any following OPP/ABM blocks.
- The companion DCN 3.0.1 offset header is required to map these field definitions to actual register addresses.
- Driver call sites outside this header are required to determine which fields are actively programmed, read-only, diagnostic-only, write-one-to-clear, or protected by specific update-lock and polling sequences.
