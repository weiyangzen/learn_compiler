# Chunk Research: chunk_2192484a568c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 10134-12636

## Scope

This chunk is a generated AMD DCN 2.0.1 ASIC register shift/mask header slice. It contains only preprocessor definitions and address-block comments; it has no C declarations, functions, storage definitions, or executable statements. The macros encode bit shifts and masks for register fields consumed by AMDGPU Display Core register helper macros in other files.

The range starts inside the `CM3` color-management block at `CM3_CM_BLNDGAM_RAMB_END_CNTL2_R` and ends inside the `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` register. Both boundaries are partial: earlier chunks contain the beginning of the `CM3` BLNDGAM RAMA/RAMB family, and the next chunk continues `MPCC_OGAM2` RAMB regions before moving into later address blocks.

## APIs And Register Macro Surface

The exported surface is a large set of `#define` constants following the generated naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask, generally with an `L` suffix.

Visible register groups include:

- `CM3_CM_BLNDGAM_RAMB_*` tail entries for programmable blend-gamma RAM B regions, including region pairs `0_1` through `32_33`. Each paired region register exposes two LUT offsets and segment counts using the repeated bit layout `offset@0`, `segments@0xc`, `offset@0x10`, `segments@0x1c`.
- `CM3_CM_*` color-management controls after blend gamma: HDR multiplier coefficient, shared/blend-gamma memory power control/status, dealpha enable, coefficient-format selectors, shaper LUT control, shaper offsets/scales, shaper RAMA/RAMB start/end/region tables, shaper/HDR3DLUT memory power state, 3D LUT mode/index/data/read-write controls, output normalization/offset/scale fields, and test-debug index/data fields.
- Address blocks `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc4_dispdec`. Each `MPCCn` block repeats top/bottom selector, OPP id, blend/control fields, stereo-mux control fields, update-lock selector/status, top/bottom gain, background color components, MPCC OGAM memory power state, stall interrupt status, and idle/busy/disabled/data-error status masks.
- Address block `dce_dc_mpc_mpc_cfg_dispdec`, covering global MPC clock gating, soft resets for MPCC0-4 and SFR/SFT units, bypass background color, stall grace window, host-read rate control, vupdate lock-set bit registers for sets 0-3, output mux/rate/flow-control fields for output 0 and 1, and denormalization clamp/mode fields for output 0 and 1.
- Address blocks `dce_dc_mpc_mpcc_ogam0_dispdec`, `dce_dc_mpc_mpcc_ogam1_dispdec`, and the start of `dce_dc_mpc_mpcc_ogam2_dispdec`. These define MPCC output-gamma LUT mode/index/data/RAM-control fields plus RAMA/RAMB segmented exponential-region programming fields for B/G/R channels.

There are no wrapper macros, inline functions, enums, structs, or type definitions in this chunk.

## Control Flow

There is no local control flow. Runtime behavior is created only when other AMD Display Core code includes this header and passes these masks/shifts to register access helpers.

The implied external flow is:

1. Display code selects an ASIC block instance such as CM3, MPCC0-4, MPC output 0/1, or MPCC OGAM0-2.
2. Register helpers read, compose, or write 32-bit MMIO register values using a field macro's mask and shift.
3. Hardware interprets the resulting field values to configure color pipeline LUTs, MPCC blending/output selection, vupdate locking, reset/clock state, memory power state, status clearing, interrupt masking/acknowledgement, and output denormalization.

The chunk itself performs no branching, validation, locking, or MMIO.

## State And Data Effects

The file contributes compile-time constants only. It allocates no memory and maintains no software state.

Hardware state affected by consumers of these macros includes:

- CM3 color-processing state: blend-gamma RAMB region layout, shaper LUT/RAM programming, HDR multiplier, coefficient formats, 3D LUT addressing/data format, and related memory power controls.
- MPCC state for five compositor slices: top/bottom source routing, OPP routing, alpha/blend modes, global alpha/gain, stereo-mux polarity controls, update-lock status selection, background color, OGAM memory power, stall interrupt bits, and status/error flags.
- MPC global state: display-clock gating bit, soft-reset bits for MPCC/SFR/SFT/MPC units, vupdate lock registers, output mux selection, output rate/flow-control status/ack fields, and denormalization clamp ranges.
- MPCC OGAM state: per-instance LUT index/data/RAM bank selection/config status plus RAMA/RAMB piecewise exponential curve programming.

Several visible fields are status or clear/ack controls (`*_STATUS`, `*_CLEAR`, `*_ACK`, `*_INT_MASK`, `*_EXCEPTION_ACK`). Misuse by consumers can clear hardware latches or mask interrupts, but this chunk itself has no side effects.

## Dependencies

This chunk depends on the surrounding generated register-header ecosystem:

- Register address macros for the same register names are expected in nearby generated headers, typically an `*_offset.h` file in the same ASIC register tree. This `*_sh_mask.h` file only gives field layout.
- Display Core code usually consumes these macros through register helper layers that combine `reg`, `mask`, and `shift` tables for a hardware generation.
- Naming and field layouts must stay aligned with DCN 2.0.1 hardware register specifications and with sibling instance blocks outside this chunk.
- The repeated instance families (`MPCC0` through `MPCC4`, `MPCC_OGAM0` through `MPCC_OGAM2`) depend on identical field layouts across instances; instance selection is represented by the macro prefix, not by runtime data here.

No standard-library headers, kernel APIs, or local C symbols are referenced directly in this range.

## Risks And Invariants

- The chunk is generated-style data. Manual edits are high risk because one incorrect mask/shift silently corrupts register programming while still compiling.
- Mask/shift pairs must match exactly. For example, two adjacent 16-bit fields commonly use shifts `0x0` and `0x10` with masks `0x0000FFFFL` and `0xFFFF0000L`; packed 12-bit or 14-bit fields use different masks. Consumers generally trust these constants and do not rederive widths.
- Register instance repetition is an invariant. `MPCC0` through `MPCC4` expose the same field names and masks in this chunk; divergence may indicate either a hardware exception or a generation error requiring source-spec confirmation.
- LUT region macros use positional, repeated layouts for many region pairs. Dropping or renaming one region pair can break table-driven code that expects complete 0-33 region coverage.
- Some fields represent write-one-to-clear or acknowledge semantics in hardware naming (`*_CLEAR`, `*_ACK`, `*_STATUS_CLEAR` in nearby families). Using a mask as if it were a passive status field can cause destructive register writes in consumer code.
- The line range is not syntactically independent C. It starts after earlier `CM3_CM_BLNDGAM_RAMB_*` definitions and ends before completing the `MPCC_OGAM2` RAMB region sequence.

## Unresolved Cross-Chunk References

- The file prologue, include guards, generation metadata, and initial DCN/DCHUB/HUBP register families are outside this chunk.
- The start of the `CM3_CM_BLNDGAM_RAMA/RAMB` family is in the previous chunk; this range only contains the tail of RAMB and later CM3 color-management fields.
- The `MPCC_OGAM2` block is incomplete here. Region pairs after `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` and the subsequent `MPCC_OGAM3` block begin in the next chunk.
- The matching register address/offset definitions and the C files that build AMD Display Core register tables are outside this chunk.
- Hardware semantic details, allowed enumerated values for fields such as `MPCC_MODE`, `MPCC_ALPHA_BLND_MODE`, `CM_3DLUT_MODE`, or `MPC_OUT_DENORM_MODE`, and reset defaults are not encoded in this header slice.
