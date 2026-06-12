# Chunk Research: chunk_4ee4d40d7c42_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 48854-51075

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 shift/mask header. It contains 2,222 preprocessor `#define` lines and no C functions, structs, enums, include directives, or executable statements. The visible macros describe register bitfield shifts and masks for MPCC MCM instances 1, 2, and 3.

The chunk begins inside the `MPCC_MCM1_MPCC_MCM_SHAPER_RAMA_REGION_*` table at region pair 18/19. It then finishes the visible `MPCC_MCM1` shaper RAMA/RAMB, 3DLUT, 1DLUT RAMA/RAMB, and memory-power mask definitions; covers a full analogous `MPCC_MCM2` sequence; and starts the analogous `MPCC_MCM3` sequence. The chunk ends inside `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29`, after the four shift macros but before the matching mask macros.

## APIs And Data Defined

The public API surface is generated macro constants named in the form:

- `MPCC_MCM<n>_<REGISTER>__<FIELD>__SHIFT`
- `MPCC_MCM<n>_<REGISTER>__<FIELD>_MASK`

Within this range the macros define 1,111 visible `__SHIFT` constants and 1,117 visible `_MASK` constants across 390 distinct register names. The uneven count is caused by chunk boundaries: the first line starts after previous masks for earlier regions, and the last line stops before masks for the final visible region pair.

Major visible register families are:

- `MPCC_MCM_SHAPER_*`: shaper LUT mode/current state, RGB offsets and scales, LUT index/data/write-enable fields, and RAMA/RAMB expansion region controls.
- `MPCC_MCM_3DLUT_*`: 3D LUT mode, read/write control, index/data/data-30bit, output offsets, and output normalization factor.
- `MPCC_MCM_1DLUT_*`: 1D LUT control, LUT index/data, RAMA/RAMB start/end/slope/base/offset fields, and many expansion region descriptors.
- `MPCC_MCM_MEM_PWR_CTRL`: power force, disable, low-power mode, and power-state fields for shaper, 3DLUT, and 1DLUT memories.

The repeated region descriptor registers use a stable packed layout:

- Region `N` LUT offset at shift `0x0`, mask `0x000001FFL`.
- Region `N` segment count at shift `0xc`, mask `0x00007000L`.
- Region `N+1` LUT offset at shift `0x10`, mask `0x01FF0000L`.
- Region `N+1` segment count at shift `0x1c`, mask `0x70000000L`.

Start and end controls expose per-channel RGB fields. Shaper RAM start controls use `EXP_REGION_START_*` at shift `0x0` with mask `0x0003FFFFL` and `EXP_REGION_START_SEGMENT_*` at shift `0x14` with mask `0x07F00000L`; shaper RAM end controls use `EXP_REGION_END_*` at shift `0x0` with mask `0x0000FFFFL` and `EXP_REGION_END_BASE_*` at shift `0x10` with mask `0x3FFF0000L`. The 1DLUT RAMA/RAMB controls add separate start slope/base and end slope/base fields, including end-control pairs split across `END_CNTL1_*` and `END_CNTL2_*`.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time register metadata consumed by AMD display code through token-pasting register helper macros.

The typical consuming flow is:

1. DCN 3.5.1 code includes `dcn_3_5_1_offset.h` for register offsets and `dcn_3_5_1_sh_mask.h` for bitfield shifts and masks.
2. Register-table macros refer to symbolic field names and paste them into `__SHIFT` and `_MASK` macro names.
3. Register update helpers combine an MMIO register offset with these mask/shift constants to isolate or update the requested field.
4. Hardware programming paths use the resulting values to configure MPCC multi-color-management shaper LUTs, 3DLUTs, 1DLUTs, RAM region layouts, and memory power state.

Because this file is generated data, control-flow impact is indirect. A wrong shift or mask would not change C branch structure, but it would cause consumers to read or write the wrong bits when programming display color-management hardware.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes by itself. The constants describe fields in MPCC MCM hardware registers.

The hardware state affected by consumers includes:

- Shaper LUT selection, current mode, offsets, scale factors, LUT addressing/data, write-enable selection, and RAMA/RAMB region geometry.
- 3DLUT mode, write/read indexing, data payload fields, output offsets, and output normalization.
- 1DLUT enable/mode fields, LUT access, RAMA/RAMB piecewise region setup, per-channel start/end slope/base/offset values, and RAM banking.
- Memory power policy/state for the shaper, 3DLUT, and 1DLUT memories in MPCC MCM instances 1 and 2. MPCC_MCM3 memory-power definitions are not visible in this chunk and likely live after the requested range.

The visible packed fields imply value-width constraints: LUT offsets are 9 bits, region segment counts are 3 bits, shaper start values are 18 bits, shaper start-segment values are 7 bits, shaper end values are 16 bits, shaper end-base values are 14 bits, and many offsets or bases use 18- or 19-bit masks. Callers must pre-scale and clamp values before field insertion; this header only supplies masks and shifts.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header and the matching offset header for DCN 3.5.1 resource construction.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c` includes this header for DCN 3.5.1 interrupt-service register definitions, although this MPCC MCM slice is color-management oriented rather than IRQ-specific.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c` includes this header for DMUB-facing DCN 3.5.1 register definitions.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h` is the necessary companion offset file; this chunk supplies bit positions but not register addresses.
- Consumers depend on AMD display register helper macros and MMIO update paths that expect exact generated names with `__SHIFT` and `_MASK` suffixes.
- Neighbor DCN generated headers define closely related MPCC MCM field layouts for other ASIC versions, but this file is the DCN 3.5.1 contract.

## Risks And Invariants

- The core invariant is generated register-map fidelity. Any numeric change to a mask or shift can silently corrupt MPCC color-management programming.
- Macro spelling is part of the API. Token-pasting consumers require exact instance prefixes such as `MPCC_MCM1`, `MPCC_MCM2`, and `MPCC_MCM3`, exact register names, and exact `__SHIFT`/`_MASK` suffixes.
- Repeated blocks should remain structurally aligned across instances. `MPCC_MCM2` appears complete in this chunk; `MPCC_MCM1` and `MPCC_MCM3` are partial because of range boundaries.
- Region pair macros must remain paired. For each `REGION_N_N+1` register, the two shift fields and two mask fields for both regions form one logical unit.
- The shaper and 1DLUT RAMA/RAMB tables use similar names and repeated masks but are not interchangeable. Copying RAMA values into RAMB, or shaper definitions into 1DLUT definitions, would compile if names still exist but program the wrong hardware field.
- Some masks cover high bits, such as `0xFFFF0000L` and `0x70000000L`; sign-sensitive or width-sensitive code must treat these constants as unsigned register-field masks despite the `L` suffix.
- This chunk is not a standalone header. It relies on the include guard and earlier definitions before line 48854 and continues with later definitions after line 51075.

## Unresolved Cross-Chunk References

- Lines before 48854 contain the start of the `MPCC_MCM1` block, including shaper control, offsets/scales, LUT access, RAMA start/end controls, and RAMA region pairs 0/1 through 16/17.
- Lines after 51075 contain the missing mask macros for `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29`, later `MPCC_MCM3` 1DLUT RAMB region pairs, and likely the remaining `MPCC_MCM3` memory-power definitions.
- Field-level behavioral meaning, valid value ranges beyond bit width, update sequencing, and double-buffering requirements are determined by consuming display code and hardware documentation outside this chunk.
- Absolute MMIO addresses are unresolved here; they require the companion `dcn_3_5_1_offset.h` register offsets and base-address machinery used by DCN 3.5.1 consumers.
- The generator or source database for this ASIC register map is not visible in the chunk, so intentional ASIC-specific differences between MPCC_MCM instances must be validated against generated-source provenance or adjacent chunks.
