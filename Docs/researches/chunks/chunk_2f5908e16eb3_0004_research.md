# Chunk Research: chunk_2f5908e16eb3_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 7671-10258

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 register-offset header. It contains C preprocessor constants for AMD display-core MMIO register offsets and their matching `*_BASE_IDX` segment selectors.

The range is data-only header content. It has no functions, structs, enums, inline helpers, or executable statements. It starts inside the `dce_dc_opp_abm2_dispdec` address block with the `regABM2_BL1_PWM_AMBIENT_LIGHT_LEVEL_BASE_IDX` half of a pair whose offset is just before the requested range, then covers full OPP/OPTC/DIO groups, and ends inside the `dce_dc_dio_dp2_dispdec` block at `regDP2_DP_DPHY_CRC_RESULT2`.

Visible address-block coverage includes:

- Tail of ABM instance 2 and complete ABM instance 3: PWM ambient/user/target/current/final/minimum duty controls, ABM control, adaptive contrast enhancement thresholds/slopes, histogram/luma statistics, and backlight master lock.
- OPP instance groups 0-3: display pattern generator `regDPG*`, formatter `regFMT*`, output buffer `regOPPBUF*`, OPP pipe, OPP pipe CRC, DSC remap `regDSCRM*`, OPP top, and OPP perfmon registers.
- OPTC/ODM groups: ODM input blocks `regODM0_*` through `regODM3_*`, OTG timing-generator blocks `regOTG0_*` through `regOTG3_*`, OTG CRC32 blocks 0-3, OPTC miscellaneous clock/GSL/ODM memory-power controls, and OPTC perfmon registers.
- DIO groups: HPD hotplug blocks `regHPD0_*` through `regHPD4_*`, complete DisplayPort/DIG encoder blocks for DP0/DIG0 and DP1/DIG1, and the beginning of DP2.

## APIs And Data Defined

- The visible API surface is 2,384 `#define` lines: 1,192 register-offset macros and 1,192 `*_BASE_IDX` macros.
- 1,072 visible `*_BASE_IDX` macros have value `2`, covering OPP, OPTC, HPD, DP, and DIG display register segments. 120 visible `*_BASE_IDX` macros have value `3`, covering ABM2/ABM3.
- Register macros use the generated `reg<block><instance>_<REGISTER>` naming convention. Examples include `regABM3_BL1_PWM_USER_LEVEL 0x0f3e`, `regFMT0_FMT_CONTROL 0x1840`, `regODM0_OPTC_DATA_SOURCE_SELECT 0x1aca`, `regOTG0_OTG_H_TOTAL 0x1b2a`, `regHPD0_DC_HPD_INT_STATUS 0x2080`, `regDP0_DP_LINK_CNTL 0x2108`, and `regDIG0_DIG_FE_CNTL 0x215f`.
- Complete repeated families have regular visible instance groupings:
  - OPP DPG/FMT/OPPBUF/OPP pipe/CRC families appear for instances 0-3, with base comments `0x0`, `0x168`, `0x2d0`, and `0x438`.
  - DSCRM instances 0-3 use base comments `0x0`, `0x4`, `0x8`, and `0xc`.
  - ODM input instances 0-3 use base comments `0x0`, `0x40`, `0x80`, and `0xc0`.
  - OTG instances 0-3 use base comments `0x0`, `0x200`, `0x400`, and `0x600`.
  - OTG CRC32 instances 0-3 use base comments `0x0`, `0x50`, `0xa0`, and `0xf0`.
  - HPD instances 0-4 use base comments `0x0`, `0x20`, `0x40`, `0x60`, and `0x80`.
  - DP/DIG instances start with DP0/DIG0 at base `0x0`, DP1/DIG1 at base `0x490`, and DP2 at base `0x920`.
- OTG macros cover timing totals and blank/sync windows, dynamic refresh rate controls, trigger/manual controls, update locks, master enable, interrupt positions, vertical/horizontal counts, CRC windows/results, static screen state, stereo/3D structure, GSL/global sync, DTO constants, DSC start position, pipe update status, and spare registers.
- DP macros cover link control, pixel format, MSA colorimetry/timing/VBID, stream enable, DPHY training/scrambling/CRC/fast training, secondary-data packets, audio M/N, MST/MSE scheduling, HBR2 patterns, MSO, DSC, ALPM, GSP packets, AUX-less ALPM, and stream/link symbol counters.
- DIG macros cover frontend/backend control, clock and enable control, output CRC, test/random patterns, FIFO, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI GC/DB controls, AFMT, TMDS controls, stereo sync selection, data-balance controls, and DIG version.

## Control Flow

There is no runtime control flow in this chunk. These definitions are consumed by C code through macro token pasting and compile-time register-table construction.

The typical consuming flow visible in DCN 3.6 code is:

1. A DCN 3.6 implementation includes `dcn_3_6_0_offset.h` and the matching `dcn_3_6_0_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX` tokens.
3. Helper macros such as `BASE(...)`, `SR(...)`, `SRI(...)`, `SR_ARR(...)`, or `REG_OFFSET_EXP(...)` combine `ctx->dcn_reg_offsets[reg*_BASE_IDX]` with the generated offset value.
4. The resolved absolute register address is stored in a block-specific register table or passed to generic MMIO read/write/update helpers.

This chunk therefore changes behavior only indirectly. A wrong offset or base index would send later ABM, OPP, OPTC, HPD, DP, or DIG register access to the wrong hardware address, affecting backlight/ABM behavior, output formatting, timing generation, hotplug handling, DisplayPort link training, HDMI/TMDS packet generation, CRC capture, or perfmon reads.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to derive absolute MMIO addresses.
- State affected by consumers includes ABM backlight/PWM state, ACE and histogram/luma sampling state, OPP formatter/output-buffer/pattern/CRC state, ODM input selection and memory configuration, OTG timing and update-lock state, HPD interrupt/filter state, DisplayPort stream/link-training state, HDMI/TMDS packet and audio clock-regeneration state, DSC/MSO/ALPM controls, and OPTC/ODM memory-power status.
- The repeated instance prefixes are semantically significant. For example, `regDP1_DP_LINK_CNTL` and `regDP2_DP_LINK_CNTL` name the same logical register in different link instances, not aliases.
- The paired `*_BASE_IDX` macros are part of the address contract. Consumers often construct the paired name mechanically, so offset/base-index pairs must stay synchronized even where the numeric base index is repeated across many registers.

## Dependencies

- Direct include users for this exact header are `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`; this chunk supplies offsets and base indexes only, not bit shifts or masks.
- Absolute addresses depend on generated base-offset data in `ctx->dcn_reg_offsets[]` and local helper macros such as `BASE(seg)`, `SR(reg_name)`, `SRI(reg_name, block, id)`, `SR_ARR(reg_name, id)`, and `REG_OFFSET_EXP(reg_name)`.
- Register programming depends on the broader AMD display MMIO helper layer and block register-table initializers in resource, IRQ, DMUB, timing-generator, OPP, DIO, HPD, and link-encoder code.
- Neighbor DCN revision headers may contain similar names but represent separate ASIC register contracts and cannot be substituted blindly.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. Editing one numeric offset or one base index can silently retarget MMIO.
- Offset and base-index macros must remain paired for token-pasting consumers. This requested line range itself cuts across pair boundaries, but the complete file should preserve each pair.
- Instance numbering and repeated block shape must stay aligned. Many groups differ only by instance digit and address stride, so copy/paste or generator errors are hard to spot by visual inspection.
- Duplicate-looking logical names across instances are intentional. A duplicate-suffix checker must account for prefixes such as `OTG0`, `OTG1`, `DP0`, `DP1`, and `DIG0`, `DIG1`.
- Numeric gaps are normal in generated hardware maps. Missing offsets inside a sequence do not by themselves imply missing macros.
- Manual formatting must preserve the `reg` prefix, instance digit placement, and `_BASE_IDX` suffix because DCN code constructs these identifiers through preprocessor concatenation.
- The chunk is not a standalone C header fragment. It begins after the `regABM2_BL1_PWM_AMBIENT_LIGHT_LEVEL` offset macro and ends before the matching `regDP2_DP_DPHY_CRC_RESULT2_BASE_IDX` macro.

## Unresolved Cross-Chunk References

- Lines before 7671 contain the include guard, earlier generated register blocks, the `dce_dc_opp_abm2_dispdec` address-block comment/base address, and the `regABM2_BL1_PWM_AMBIENT_LIGHT_LEVEL` offset macro paired with the first visible line.
- Lines after 10258 contain `regDP2_DP_DPHY_CRC_RESULT2_BASE_IDX`, the rest of the DP2 block, later DIO/DIG/AUX/UNIPHY/RDPCS-related blocks, and the closing `#endif`.
- Field-level semantics for all visible registers require the matching `dcn_3_6_0_sh_mask.h` definitions outside this chunk.
- The code that decides when to program each register is outside the chunk in DCN resource, IRQ, DMUB, timing-generator, OPP, DIO, HPD, and link-encoder implementation files.
- The generator or source database for the DCN 3.6.0 ASIC register map is not visible here, so the authoritative reason for offset gaps, instance strides, and block ordering remains external.
