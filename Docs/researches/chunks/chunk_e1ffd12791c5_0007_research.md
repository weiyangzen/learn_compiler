# Chunk Research: chunk_e1ffd12791c5_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 15205-17719

## Scope

This chunk is a generated AMD DCN 3.2.1 ASIC register shift/mask header section. It contains preprocessor constants only, with no C functions, structs, statements, or runtime branches. The visible range defines 2083 `#define` entries for MPC/MPCC display-compositor register fields: each register field generally has a `__SHIFT` bit position and a `_MASK` bit mask constant.

The chunk starts inside the `MPCC2` register block and ends inside the `MPCC_OGAM3` gamut-remap block, so both edges rely on adjacent chunks for complete register coverage.

## API Surface

The exported API is the macro namespace consumed by AMD display register helpers:

- `MPCC2_*` macros, starting at line 15205 with the `MPCC2_MPCC_TOP_SEL__MPCC_TOP_SEL_MASK` tail from a register that began before this chunk, then covering `MPCC_BOT_SEL`, `MPCC_OPP_ID`, `MPCC_CONTROL`, stereo-multiplex control, update-lock selection, top/bottom gains, movable color-management location, background color channels, OGAM memory power control, and MPCC status through line 15288.
- A complete `MPCC3` block at lines 15290-15375 for the same compositor-pipe fields as `MPCC2`, including control, alpha/gain modes, update lock, background color, memory power, and status masks.
- The `dce_dc_mpc_mpc_cfg_dispdec` block at lines 15378-15569 covering global MPC clock control, soft reset bits for MPCC/SFR/SFT units, CRC control and results, bypass background colors, host-read control, DPP pending status, miscellaneous pending status, four VUPDATE lock-set register groups, and `MPC_DWB0_MUX`.
- Four per-instance MPCC output gamma/gamut blocks named `MPCC_OGAM0` through `MPCC_OGAM3`. Instances 0, 1, and 2 are complete within this chunk; instance 3 is partial.
- `MPCC_OGAM[0-3]_MPCC_OGAM_CONTROL`, `LUT_INDEX`, `LUT_DATA`, and `LUT_CONTROL` fields provide control/status bits for output gamma LUT mode, RAM selection, PWL disable, host/debug access, color selection, and config mode.
- `MPCC_OGAM[0-3]_MPCC_OGAM_RAMA_*` and `RAMB_*` macros define packed fields for double-buffered output gamma piecewise-linear RAMs: per-channel start point, start segment, start slope, start base, end base, end value, end slope, per-channel offsets, and region descriptors from `0_1` through `32_33`.
- `MPCC_OGAM[0-3]_MPCC_GAMUT_REMAP_*` and `MPC_GAMUT_REMAP_Cij_Ckl_[AB]` macros define coefficient-format, mode/current-mode, and packed 16-bit coefficient fields for the A/B gamut-remap matrices.

All macro values are literal bit positions and masks such as `0x0`, `0x10`, `0x000001FFL`, `0x70000000L`, and `0xFFFF0000L`. No helper macros are defined in this chunk.

## Control Flow

There is no runtime control flow. The only "flow" is compile-time token substitution:

- Resource code includes `dcn/dcn_3_2_1_sh_mask.h` alongside the matching offset header.
- Register-list macros in DCN resource headers use names such as `SRII(MPCC_OGAM_CONTROL, MPCC_OGAM, inst)` to form instance-specific register names.
- Register helper macros such as `FN(reg_name, field)` concatenate `reg_name##__##field` and depend on the generated `__SHIFT`/`_MASK` names from this header.
- Runtime register writes elsewhere call helpers such as `REG_SET`, `REG_SET_2`, and related macros, which pass these shifts and masks into generic register access functions.

Because this chunk is purely declarative, errors here affect downstream register programming indirectly through compiled constants rather than through local branches.

## State Model

The macros describe hardware state fields, not software-owned mutable state:

- `MPCC2` and `MPCC3` fields model compositor-pipe selection, blending, alpha/gain, stereo muxing, update-lock state, background color, memory power state, and status flags.
- MPC global fields model clock gating/test clock selection, soft reset bits, CRC capture routing/results, pending-update indicators, VUPDATE lock routing/current values, and DWB mux selection.
- `MPCC_OGAM0` through `MPCC_OGAM3` model per-compositor output gamma and gamut-remap state. The RAM A/B duplication implies double-buffered LUT programming, while `*_CURRENT` fields expose active hardware-selected state.
- Region fields pack two PWL regions per register. For each pair, lower bits carry one LUT offset/segment count and upper bits carry the next region's offset/segment count.
- Gamut-remap coefficient registers pack two 16-bit coefficients per 32-bit register, with separate A and B coefficient banks.

## Dependencies

Visible dependencies are name-contract dependencies rather than include-time C symbols:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes this header and the matching `dcn_3_2_1_offset.h` header.
- `dcn321_resource.c` defines address-expansion helpers such as `SRI` and `SRII`; these concatenate generated offset names with register names and fill resource register structures.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h` defines `MPC_COMMON_REG_LIST_DCN1_0_RI`, `MPC_REG_LIST_DCN3_0_RI`, and `MPC_REG_LIST_DCN3_2_RI`, which reference many register names present in this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h` defines `FN(reg_name, field)` and `REG_SET*` helpers that expect each `reg__field` token to resolve to a shift/mask pair.
- Enum headers such as `soc21_enum.h` provide semantic values for some OGAM modes, LUT selections, read-color selections, and segment counts; this chunk provides only bit layout, not those value meanings.

## Risks

- Generated-name integrity is critical. A typo in any register or field macro breaks token-pasting users at compile time or, worse, can bind a field to an incorrect mask if the spelling still resolves to another generated constant.
- Bitfield drift between this `sh_mask` header and the matching offset/header generation would misprogram DCN 3.2.1 hardware. The same names appear across nearby DCN versions, so copy-generation mistakes may be hard to notice in review.
- The chunk boundary is not semantically aligned: it begins after a `MPCC2_MPCC_TOP_SEL` shift definition from the previous chunk and ends before the final `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B` mask definitions in the next chunk.
- Repetitive RAMA/RAMB region macros increase maintenance risk. Each region pair follows a strict offset/count packing pattern; one wrong region number or mask could corrupt only a subset of the OGAM LUT.
- Some `MPC_REG_LIST_DCN3_0_RI` users appear to reference only selected OGAM region registers (`REGION_0_1` and `REGION_32_33`) while this header defines all intermediate regions. Other color-management paths may use the full set through separate lists; that usage is outside this chunk.

## Unresolved Cross-Chunk References

- The complete `MPCC2_MPCC_TOP_SEL` definition begins before line 15205. This chunk only sees the mask at line 15205, so the matching shift and block comment must be resolved from the previous chunk.
- Any `MPCC0`/`MPCC1` blocks and earlier MPC fields are outside this line range. This chunk should not be treated as whole-file MPCC coverage.
- `MPCC_OGAM3_MPC_GAMUT_REMAP_C33_C34_B` starts at line 17717, but this chunk ends at line 17719 after the two shift definitions. The corresponding `C33_B` and `C34_B` masks are expected in the next chunk.
- The runtime code that programs the OGAM LUT and gamut-remap matrices is not present here. This chunk only exposes the bit layouts those call sites consume.
