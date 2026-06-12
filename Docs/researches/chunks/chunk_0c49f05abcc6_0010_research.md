# Chunk Research: chunk_0c49f05abcc6_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 22667-25168

## Scope

This chunk is a generated-style AMD DCN 4.1 register bitfield header slice. It contains only C preprocessor `#define` constants for register field shifts and masks. There are no functions, structs, enums, data objects, or executable statements in the requested range.

The visible API is the macro set used by AMDGPU display code to pack and unpack hardware register fields. The naming convention is consistent across the slice:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted field mask.

The chunk starts inside `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33` and ends inside `ABM2_DC_ABM1_LS_PIXEL_COUNT`, so both boundaries are incomplete.

## API Surface

Major register families visible in this chunk:

- `MPCC_MCM2_*` continuation: tail of `1DLUT_RAMA_REGION_32_33`, the complete `1DLUT_RAMB` start/slope/base/end/offset/region definitions, first and second gamut remap coefficient format/mode and coefficient pairs, MCM memory power controls, and 3DLUT fast-load select/status flags.
- Address block `dcn_dcec_mpc_mpcc_mcm3_dispdec`: `MPCC_MCM3_*` shaper controls, offsets, scales, LUT index/data/write masks, shaper RAMA/RAMB region programming, 3DLUT mode/index/data/read-write/out scaling controls, 1DLUT controls/data, first/second gamut remap definitions, memory power controls, and 3DLUT fast-load status.
- Address block `dcn_dcec_mpc_mpc_ocsc_dispdec`: `MPC_OUT0` through `MPC_OUT3` mux and denormalization controls, output CSC coefficient format bits, and per-output CSC mode and matrix coefficient pairs.
- Address blocks `dcn_dcec_opp_abm0_dispdec`, `dcn_dcec_opp_abm1_dispdec`, and start of `dcn_dcec_opp_abm2_dispdec`: repeated ABM/PWM/HGLS macro sets for backlight duty levels, ABM enable and auto-update controls, sample-rate counters, group locks, ACE controls/data, HGLS read-progress and missed-frame bits, histogram controls, luma statistics, HG/LS sample rates, histogram bin shift/index registers, indexed histogram result access, and BL master lock.

Common bit layouts in this slice include:

- paired 16-bit coefficient fields with masks `0x0000FFFFL` and `0xFFFF0000L`;
- 9-bit LUT offsets and 3-bit segment counts for region-pair registers;
- 17- to 19-bit PWM, offset, and LUT data fields;
- high-bit lock/update/status flags using masks such as `0x80000000L`, `0x40000000L`, and `0x20000000L`;
- full 32-bit data/result fields using `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The effective usage flow is compile-time substitution:

1. DCN display implementation code includes this header through the ASIC register include stack.
2. Register access helpers combine caller-provided values with the matching `__SHIFT` and `_MASK` macros.
3. The resulting bit patterns are written to, or decoded from, memory-mapped display hardware registers.

Hardware sequencing is implied by the register names and fields rather than implemented here. Fields such as `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, `*_IGNORE_MASTER_LOCK_EN`, `*_READBACK_DB_REG_VALUE_EN`, and `*_MISSED_FRAME_CLEAR` indicate that consumers must coordinate writes with double-buffered register updates, frame boundaries, and hardware readback/clear semantics outside this header.

## State Model

This header owns no C state. It describes symbolic views of hardware-backed state:

- MPCC MCM state: shaper LUT mode/current mode, shaper RAM region configuration, 1D/3D LUT host data paths, gamut remap coefficient banks, memory power state/force/disable fields, and fast-load completion/underflow status.
- MPC output state: mux source selection, rate/flow-control status and acknowledgements, denormalization clamp min/max values, denorm mode, output CSC coefficient format, CSC enable/mode, and matrix coefficient values.
- ABM state: PWM ambient/user/target/current/final/minimum duty levels, ABM enable and auto-calculation controls, sample-rate counters, double-buffer/group locks, ACE PWL programming, HGLS read progress, histogram/luma statistics, histogram bin layout, result index/data, and backlight master lock.

The mutable state lives in the display engine registers. These macros are constants used to address individual fields safely.

## Dependencies

Direct dependencies are limited to the C preprocessor and downstream code that expects these exact generated names. The macros depend structurally on matching register address definitions elsewhere in the AMDGPU DCN register headers; this file provides field encodings but not register offsets.

Typical consumers are DCN MPCC/MCM, MPC output CSC, OPP ABM, and register-helper code that uses paired shift/mask symbols to read, modify, and write register fields. Hardware documentation or the generator database is the external source of truth for whether the numeric bit positions are correct.

## Risks

- Boundary incompleteness: line 22667 lacks the preceding comment and any earlier definitions for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33`; line 25168 stops before the masks for `ABM2_DC_ABM1_LS_PIXEL_COUNT`.
- Generated repetition risk: large repeated blocks for `MPCC_MCM2`/`MPCC_MCM3`, `MPC_OUT0`-`MPC_OUT3`, and `ABM0`-`ABM2` are vulnerable to silent generator or copy/paste errors where one mask or shift differs incorrectly.
- Lock/update sequencing risk: many fields represent hardware locks, update-pending bits, frame-start update selection, missed-frame status, and clear bits. Misusing these constants in consumers could cause stale double-buffered values or missed hardware updates.
- Width and signedness risk: masks use `L` suffixes, including high-bit and all-bit values such as `0x80000000L`, `0xFF000000L`, and `0xFFFFFFFFL`; callers should keep values in unsigned register-width types to avoid signed conversion surprises.
- Naming consistency risk: several ABM blocks retain internal field names such as `ABM1_*` even under `ABM0_*` and `ABM2_*` register prefixes. This is likely generated and intentional, but downstream code must reference the exact symbol names rather than infer instance-local field prefixes.

## Unresolved Cross-Chunk References

- Previous chunk must provide the start of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33` and the broader `MPCC_MCM2` 1DLUT RAMA context.
- Next chunk must provide the remaining `ABM2_DC_ABM1_LS_PIXEL_COUNT` masks and the rest of the `ABM2` ABM/HGLS block.
- Whole-file analysis should correlate these field macros with the matching DCN 4.1 address header that defines register offsets.
- Runtime behavior and safe programming order for MCM LUTs, MPC output CSC, ABM locks, and HGLS/ACE updates must be resolved in the DCN implementation sources that consume these macros.
