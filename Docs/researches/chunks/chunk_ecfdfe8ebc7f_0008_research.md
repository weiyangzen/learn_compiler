# Chunk Research: chunk_ecfdfe8ebc7f_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`  
Line range: 17720-20177

## Scope

This chunk is a generated AMD DCN 3.2.1 register shift/mask header segment. It contains no C functions, types, includes, or executable statements. Its API surface is a large set of preprocessor constants that describe bit positions and masks for MPCC MCM color-management registers in the display MPC path.

The chunk starts with the final two mask macros for `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B`, then covers the full `dce_dc_mpc_mpcc_mcm0_dispdec` and `dce_dc_mpc_mpcc_mcm1_dispdec` address blocks. It then begins `dce_dc_mpc_mpcc_mcm2_dispdec` and ends partway through `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`.

Major register families visible here:

- MPCC MCM shaper controls, offsets, scales, LUT index/data/write controls, and RAM A/B piecewise region tables.
- MPCC MCM 3D LUT mode, index, 16-bit/30-bit data, read/write control, output normalization, and output offset/scale fields.
- MPCC MCM 1D LUT control, index/data/control fields, RAM A/B start/end/offset fields, and RAM A/B region tables.
- MPCC MCM memory power control for instances 0 and 1.

## APIs

The public interface is macro-only. Each hardware field is exposed through generated names of the form:

- `REGISTER__FIELD__SHIFT` for the field bit offset.
- `REGISTER__FIELD_MASK` for the field bit mask.

The visible instance prefixes are `MPCC_MCM0_`, `MPCC_MCM1_`, and `MPCC_MCM2_`. Instances 0 and 1 are complete in this range; instance 2 is partial. These macros are intended to be paired with register address macros from companion generated headers such as `dcn_3_2_1_offset.h`, then consumed by AMD display register helper macros that build field tables with `SF(...)`-style references.

Important field groups include:

- Mode/status fields such as `MPCC_MCM_SHAPER_LUT_MODE`, `MPCC_MCM_SHAPER_MODE_CURRENT`, `MPCC_MCM_3DLUT_MODE`, `MPCC_MCM_3DLUT_MODE_CURRENT`, `MPCC_MCM_1DLUT_MODE`, `MPCC_MCM_1DLUT_SELECT`, and their current-state mirrors.
- LUT programming ports such as shaper `LUT_INDEX`, `LUT_DATA`, write-enable masks, 3D LUT index/data/read-write controls, and 1D LUT LUT index/data/control fields.
- RAM A/B region descriptor fields that repeat for paired regions `0_1` through `32_33` in complete blocks, using LUT offset and number-of-segments subfields.
- Per-channel color fields for R/G/B start, end, slope, base, offset, scale, and output offset/scale values.
- Memory power control fields for MCM0 and MCM1, including force, disable, shutdown, light-sleep, deep-sleep, and status bits.

## Control Flow

There is no executable control flow. The logical flow is the generated hardware-register order:

1. Finish the tail of the preceding OGAM3 gamut-remap register.
2. Define the complete MPCC MCM0 color pipeline programming surface: shaper, 3D LUT, 1D LUT, RAM A/B tables, and memory power control.
3. Repeat the same complete surface for MPCC MCM1.
4. Begin the same surface for MPCC MCM2 and stop in the 1D LUT RAM A region-table definitions.

Within each register comment, the generator generally emits all `__SHIFT` macros before the corresponding `_MASK` macros. For paired region registers, the low region usually occupies bits starting at `0x0`/`0xc`, and the high region uses `0x10`/`0x1c`, with masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

## State

The state represented here is hardware MMIO register state, not C program state. The macros describe how driver code can read or program:

- Shaper LUT enable/mode state, current mode feedback, per-channel offsets/scales, LUT write selection, and RAM A/B shaper region segmentation.
- 3D LUT mode and size, active/current mode feedback, RAM selection, 30-bit access mode, read selection, packed 16-bit data words, and output normalization/offset/scale.
- 1D LUT mode, bank selection, PWL disable, current mode/select feedback, host/debug/read/write controls, per-channel RAM A/B start/end/slope/base/offset parameters, and region tables.
- MPCC MCM memory power behavior and status for the complete MCM0 and MCM1 blocks.

The chunk exposes register fields that likely participate in double-buffered or banked color programming: the repeated RAM A/RAM B definitions and `*_CURRENT` fields imply a hardware-controlled transition between programmed and active state. The ordering, lock/update requirements, and timing of those transitions are not defined in this header.

## Dependencies

The chunk depends on generated AMD register naming conventions and hardware register databases:

- Companion offset/base-index macros are needed to turn these field masks into concrete MMIO accesses.
- AMD display MPC/MPCC code must use matching generated field names when constructing register field tables.
- Hardware documentation or generated metadata is needed for valid enum values for modes, LUT sizes, RAM selection, read selection, power-state controls, and configuration modes.
- Adjacent chunks in this same header provide the missing beginning of the OGAM3 register at the top edge and the rest of MPCC MCM2 at the bottom edge.

No local include dependencies, function calls, locks, or helper definitions are introduced in this chunk.

## Risks And Edge Cases

- The first two lines are only mask macros for `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B`; the matching shifts and register context are in the preceding chunk.
- The range ends after only the first two shift macros for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9`; the remaining shifts/masks for that register and later MCM2 RAM A/B definitions are in the following chunk.
- MCM0 and MCM1 are complete and highly repetitive; using an MCM0 field table with MCM1 or MCM2 register addresses would compile but target the wrong hardware instance.
- Generated names such as `*_WRITE_EN_MASK_MASK` and memory-power fields ending in `_MASK` are intentional artifacts of fields whose hardware names include `MASK`; manual renaming would break consumers.
- Several masks are packed multi-field values in one 32-bit register. Incorrect shift/mask pairing can silently corrupt neighboring color parameters or region descriptors.
- Multi-bit fields accept many numeric values syntactically, but valid mode values are not encoded here. Invalid LUT mode, size, bank, or power-state values would only fail at hardware behavior level.
- `L`-suffixed constants should be handled with the expected 32-bit register width in call sites to avoid signedness or promotion surprises when composing values.

## Unresolved Cross-Chunk References

- Previous chunk: complete `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B` field context, including the `C33_B` and `C34_B` shift macros and preceding OGAM3 gamut-remap registers.
- Following chunk: remaining `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_8_9` definitions, the rest of MCM2 1D LUT RAM A/RAM B tables, and likely MCM2 memory power control.
- Companion generated headers: register offsets and base indices for these masks, especially `dcn_3_2_1_offset.h`.
- Runtime users: MPC/MPCC color-management code that maps these masks into register field structs, serializes LUT programming, selects RAM A vs RAM B, and coordinates updates with display timing.
