# Chunk Research: chunk_66fff8efb31c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 7656-10197

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 register-offset header. It contains C preprocessor constants for display-core MMIO register offsets and their paired `*_BASE_IDX` segment selectors.

The range is data-only header content. It has no functions, structs, enums, inline helpers, or executable statements. It starts inside the `dcn_dc_opp_fmt2_dispdec` block with the tail of `regFMT2_*` definitions, covers complete OPP/OPTC/DIO block groups for several instances, and ends inside the `dcn_dc_dio_dig4_dispdec` block at `regDIG4_HDMI_ACR_48_0`.

Visible address-block coverage includes:

- Tail of OPP formatter instance 2: `regFMT2_FMT_DYNAMIC_EXP_CNTL` through `regFMT2_FMT_422_CONTROL`.
- OPPBUF, OPP pipe, pipe CRC, display pattern generator, formatter, DSC remap, and top-level OPP controls for OPP instances 2 and 3 where applicable.
- ODM input blocks `regODM0_*` through `regODM3_*`, four OTG timing-generator blocks `regOTG0_*` through `regOTG3_*`, and OPTC miscellaneous clock/GSL/ODM memory-power controls.
- HPD hotplug blocks `regHPD0_*` through `regHPD4_*`.
- DisplayPort link blocks `regDP0_*` through `regDP4_*`.
- Digital encoder blocks `regDIG0_*` through `regDIG3_*`, plus the beginning of `regDIG4_*`.

## APIs And Data Defined

- The API surface is 2,394 `#define` lines: 1,197 register-offset macros and 1,197 matching `*_BASE_IDX` macros.
- Register macros use the generated `reg<block><instance>_<REGISTER>` naming convention. Examples include `regODM0_OPTC_DATA_SOURCE_SELECT 0x1acb`, `regOTG0_OTG_H_TOTAL 0x1b2a`, `regHPD0_DC_HPD_INT_STATUS 0x1ed4`, `regDP0_DP_LINK_CNTL 0x2108`, and `regDIG0_DIG_FE_CNTL 0x208b`.
- Every visible `*_BASE_IDX` value in this chunk is `2`, so consumers route these offsets through display register segment index 2.
- Complete repeated families in this range have regular instance strides:
  - ODM input instances 0-3 use base comments `0x0`, `0x40`, `0x80`, and `0xc0`, with eight visible registers each.
  - OTG instances 0-3 use base comments `0x0`, `0x200`, `0x400`, and `0x600`, with 104 visible registers each.
  - HPD instances 0-4 use base comments `0x0`, `0x20`, `0x40`, `0x60`, and `0x80`, with five visible registers each.
  - DP and DIG link-encoder instances 0-4 share base comments `0x0`, `0x400`, `0x800`, `0xc00`, and `0x1000`; DP0-4 each have 83 visible registers, DIG0-3 each have 53 visible registers, and DIG4 is partial in this chunk.
- OTG macros cover horizontal/vertical timing, DRR, trigger/manual flow control, update locks, master enable, interrupt positions, CRC windows/results, static screen, 3D structure, GSL/global sync, DTO constants, DSC start position, pipe update status, and spare registers.
- DP macros cover link control, pixel format, MSA colorimetry/timing/VBID, stream enable, DPHY training/scrambling/CRC/fast training, secondary-data packets, audio M/N, MST/MSE scheduling, HBR2 patterns, MSO, DSC, ALPM, GSP packets, and AUX-less ALPM controls.
- DIG macros cover frontend control, output CRC, test patterns, FIFO, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI GC/DB controls, TMDS controls, AFMT, backend enable, version, and forced disable. The visible DIG4 portion stops before the later HDMI ACR status, AFMT, backend, and TMDS registers.
- OPTC miscellaneous macros define `regGSL_SOURCE_SELECT`, `regOPTC_CLOCK_CONTROL`, `regODM_MEM_PWR_CTRL`, `regODM_MEM_PWR_CTRL3`, `regODM_MEM_PWR_STATUS`, and `regOPTC_MISC_SPARE_REGISTER`.

## Control Flow

There is no runtime control flow in this chunk. These definitions are consumed by C code that builds register address tables at compile time or during DCN 3.2 resource initialization.

The typical consuming flow is:

1. A DCN 3.2 implementation file includes `dcn_3_2_0_offset.h` and the matching `dcn_3_2_0_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX` tokens.
3. Helper macros such as `BASE(...)`, `SR(...)`, `SRI(...)`, or `REG(...)` combine `ctx->dcn_reg_offsets[reg*_BASE_IDX]` or `DCE_BASE.instance[0].segment[...]` with the generated offset value.
4. The resolved address is stored in a register table or passed to generic MMIO read/write/update helpers.

This chunk therefore changes behavior only indirectly. A wrong offset or base index would send later HPD, OTG, DP, DIG, ODM, OPP, or OPTC register access to the wrong hardware address, changing display timing, link training, stream formatting, packet generation, CRC capture, hotplug handling, or memory-power control.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to derive absolute MMIO addresses.
- State affected by consumers includes OPP formatter/output-buffer/CRC state, ODM input selection and memory configuration, OTG timing and update-lock state, hotplug interrupt/filter state, DisplayPort stream/link-training state, HDMI/TMDS packet and audio clock-regeneration state, DSC/MSO/ALPM controls, and OPTC/ODM memory-power status.
- The repeated instance prefixes are semantically significant. For example, `regDP2_DP_LINK_CNTL` and `regDP3_DP_LINK_CNTL` name the same logical register in different link instances, not interchangeable aliases.
- The paired `*_BASE_IDX` macros are part of the address contract. In this chunk all visible pairs use base index `2`, but consumers still rely on the pair existing with the exact pasted name.

## Dependencies

- DCN 3.2 display code includes this header from files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`; this chunk supplies only offsets and base indexes, not shifts or masks.
- Absolute addresses depend on generated base-address data and local macros such as `BASE(seg)`, `SR(reg_name)`, `SRI(reg_name, block, id)`, and `REG(reg_name)`.
- Register programming depends on the broader AMD display MMIO helper layer, including generic register read/write/update functions and block-specific register-table initializers.
- Neighbor offset headers for other DCN revisions, such as `dcn_3_1_0_offset.h`, `dcn_3_2_1_offset.h`, or `dcn_3_6_0_offset.h`, may contain similar names but are separate ASIC contracts and cannot be substituted blindly.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Editing one numeric offset or one base index can silently retarget MMIO.
- Offset and base-index macros must remain paired. Token-pasting consumers compile against both names, so removing or renaming only one side breaks builds or address construction.
- Instance numbering and repeated block shape must stay aligned. DP/DIG instance strides and OTG/ODM/HPD instance groups are easy to corrupt with copy/paste edits because most names differ only by one digit.
- Duplicate-looking logical names across instances are intentional. A duplicate-value or duplicate-suffix checker must account for instance prefixes and address-block base comments.
- Gaps in numeric offsets are also intentional in generated hardware maps. Missing values do not by themselves imply missing macros.
- The line range is not a standalone C header fragment. It starts after earlier `regFMT2_FMT_CLAMP_COMPONENT_*` definitions and ends before the rest of the `regDIG4_*` block.
- Manual regeneration or formatting must preserve the `reg` prefix, instance digit placement, and `_BASE_IDX` suffix because DCN code constructs these identifiers through macro token pasting.

## Unresolved Cross-Chunk References

- Lines before 7656 contain the include guard, earlier DCN 3.2 register blocks, and the beginning of `dcn_dc_opp_fmt2_dispdec`, including at least the preceding `regFMT2_FMT_CLAMP_COMPONENT_B` pair.
- Lines after 10197 contain the remainder of `dcn_dc_dio_dig4_dispdec`, later DIO/AUX/UNIPHY/RDPCS-related blocks, and the closing `#endif`.
- Field-level semantics for all visible registers require the matching `dcn_3_2_0_sh_mask.h` definitions outside this chunk.
- The code that decides when to program each register is outside the chunk in DCN resource, timing-generator, link-encoder, GPIO/HPD, IRQ, clock-manager, and DMUB implementation files.
- The generator or source database for this ASIC register map is not visible here, so the authoritative reason for offset gaps, instance strides, and block ordering remains external.
