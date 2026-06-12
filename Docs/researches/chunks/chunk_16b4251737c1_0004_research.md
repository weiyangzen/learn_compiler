# Chunk Research: chunk_16b4251737c1_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 7838-10387

## Scope

This chunk is a generated-style register offset slice for AMD DCN 3.0.2 display hardware. It contains preprocessor constants only: every hardware register has a `mm...` offset macro and usually a paired `mm..._BASE_IDX` macro. The chunk does not contain functions, structs, enums, include guards, or field masks.

The requested line range starts inside the `OTG0` address block: `mmOTG0_OTG_H_TOTAL` and its base index are just before the chunk at lines 7835-7836, while line 7838 begins at `mmOTG0_OTG_H_BLANK_START_END_BASE_IDX`. The range ends inside the `DP2` address block at `mmDP2_DP_GSP10_CNTL_BASE_IDX`; the final `DP2` entries `GSP11_CNTL` and `GSP_EN_DB_STATUS` continue immediately after the chunk.

Within the requested range there are 2,417 `#define` lines, 1,209 visible `_BASE_IDX` definitions, and 34 visible `addressBlock` comments. All visible `_BASE_IDX` constants are `2`, indicating these offsets are added through DCN base segment index 2 by consuming register-list macros.

## APIs And Data Defined

The public surface of this chunk is its macro namespace. Consumers include this header and use token-pasting helpers such as `SR`, `SRI`, and `SRII` in `dcn302_resource.c` to compute absolute register addresses as `BASE(mm..._BASE_IDX) + mm...`.

Visible register families include:

- Partial `OTG0` timing-generator offsets for horizontal/vertical timing, trigger controls, flow control, stereo, snapshots, interrupts, CRC windows/data, global sync, dynamic refresh rate, DTO, DSC start position, pipe update status, and spare register.
- Complete `OTG1` through `OTG4` blocks. Each is a repeated timing-generator instance with the same logical register names as `OTG0`, but with instance-specific offsets. The block comments show base address increments of `0x200`, `0x400`, `0x600`, and `0x800` for `OTG1` through `OTG4`.
- OPTC miscellaneous registers such as `OPTC_INPUT_GLOBAL_CONTROL`, `OPTC_DATA_SOURCE_SELECT`, `OPTC_INPUT_CLK_CONTROL`, and stereo-control aliases, plus `ODM_MEM_PWR_CTRL` and GSL source selection.
- DC perf monitor blocks for OPTC and DIO, exposing performance counter control, state, current value, high, and low registers.
- DIO I2C/DDC registers for setup, speed, transaction slots, data, EDID detect, and read-request interrupt handling.
- DIO misc registers including scratch registers, memory power controls/status, clock controls, soft reset, HDMI RX status timer, and generic interrupt message/clear registers.
- HPD0 through HPD4 hot-plug-detect blocks, each exposing interrupt status/control, HPD control, fast training control, and toggle filter control.
- DP AUX0 through AUX4 blocks for AUX control, software control/status/data, arbitration, interrupts, low-speed status/data, DPHY TX/RX control/status, GTC sync, and PHY wake control.
- DIG0 through DIG2 encoder-related blocks, each split into VPG packet registers, AFMT audio packet/register controls, DME controls, DIG/HDMI/TMDS frontend-backend controls, and DP link registers.
- DP0 and DP1 complete visible link blocks, and a partial DP2 link block. These define link control, pixel format, MSA, video timing, DPHY training/CRC, secondary data packets, MST/MSE allocation, MSO, DSC, metadata, ALPM, and GSP controls.

## Control Flow

There is no runtime control flow in this range. The chunk is declarative preprocessor data.

Compile-time control happens indirectly through macro expansion in the DCN 3.0.2 resource layer:

- `dcn302_resource.c` includes `dcn/dcn_3_0_2_offset.h` together with the matching `dcn_3_0_2_sh_mask.h`.
- Register-list macros paste names such as `mmOTG3_OTG_CONTROL_BASE_IDX` and `mmOTG3_OTG_CONTROL` into initializer expressions.
- `BASE(seg)` expands a base-index macro into `DCN_BASE__INST0_SEG...`, then adds the visible offset macro to produce an address stored in driver register tables.
- Higher-level DC code later uses those tables for MMIO reads/writes. This chunk does not perform the reads/writes itself and does not encode sequencing constraints beyond preserving register identity and address arithmetic.

## State And Data Effects

The chunk creates no runtime storage and mutates no state by itself. Its state impact is indirect: any driver object initialized from these macros will use these constants as the hardware MMIO addresses for DCN 3.0.2 display timing, link, AUX, HPD, I2C, audio packet, and performance monitor operations.

The paired offset/base-index convention is the main data invariant. A register macro such as `mmDP2_DP_LINK_CNTL` gives the per-segment offset (`0x2308` in this chunk), while `mmDP2_DP_LINK_CNTL_BASE_IDX` selects the DCN base segment (`2`). Both values must match the same physical register; if either half is wrong, resource initialization can silently point a register-table slot at the wrong MMIO address.

Repeated instance blocks are also positional state. OTG, HPD, AUX, VPG/AFMT/DME/DIG, and DP blocks follow regular per-instance naming and offset spacing. Consumers generally select an instance by macro name construction rather than by iterating over this file, so a missing or inconsistently named macro fails compilation, while a wrong value compiles and becomes a hardware-addressing bug.

## Dependencies

The direct dependency is the AMDGPU/DCN register infrastructure:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header.
- The same resource file defines `BASE_INNER`, `BASE`, `SR`, `SRI`, and `SRII`, which consume the `_BASE_IDX` and offset macros visible here.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`; this offset header supplies addresses, while the shift/mask header supplies register field positions and masks.
- DCN base-address macros such as `DCN_BASE__INST0_SEG2` must be available from the included SoC/IP offset headers used by the same resource layer.
- Many names mirror adjacent ASIC offset headers (`dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, `dcn_3_0_3_offset.h`, and older DCN/DCE headers), so generated consistency across chip variants is an implicit dependency for common resource code.

## Risks And Invariants

- The chunk boundaries are not semantic boundaries. The beginning omits the first `OTG0` offset pair, and the end omits the last two `DP2` offset pairs. A merger must combine neighboring chunks before making whole-block conclusions.
- This file appears generated or register-database-derived. Manual edits are risky because the names, offsets, base indices, and block comments must remain synchronized with hardware documentation and the matching shift/mask header.
- Most errors will not be caught by type checking. A typo in a macro name may compile-fail if consumed, but an incorrect numeric address or `_BASE_IDX` can compile and cause incorrect MMIO access at runtime.
- Instance regularity is important. OTG1-OTG4, AUX0-AUX4, HPD0-HPD4, and DIG/DP0-DIG/DP2 blocks use predictable offset strides; a single out-of-pattern value should be treated as suspicious unless confirmed by the ASIC register source.
- Register names encode hardware behavior but this chunk does not define valid programming order. For example, timing, DRR, DSC, DP training, AUX, HPD, HDMI, audio, and power-control registers all need sequencing rules from driver code and hardware specs outside this chunk.
- All visible `_BASE_IDX` values are `2`. If a future generator changes only some base indices, consuming `BASE(...)` arithmetic must be checked carefully because the resource macros assume the base-index macro names are trustworthy.

## Unresolved Cross-Chunk References

- The full `OTG0` block starts before line 7838; `mmOTG0_OTG_H_TOTAL`, `mmOTG0_OTG_H_TOTAL_BASE_IDX`, and the non-base `mmOTG0_OTG_H_BLANK_START_END` are outside this chunk.
- The `DP2` block continues after line 10387 with `mmDP2_DP_GSP11_CNTL`, `mmDP2_DP_GSP11_CNTL_BASE_IDX`, `mmDP2_DP_GSP_EN_DB_STATUS`, and `mmDP2_DP_GSP_EN_DB_STATUS_BASE_IDX`.
- DIG3 and later related VPG/AFMT/DME/DIG/DP instance blocks begin after this chunk, so this range covers only DIG0-DIG2 and DP0-DP2 portions of the repeated encoder/link pattern.
- Register field masks, shifts, and semantic bit meanings are in `dcn_3_0_2_sh_mask.h`, not in this chunk.
- Runtime sequencing and error handling for these registers are in AMD display resource, link, timing-generator, AUX, HPD, and encoder code outside this header.
- The generator or authoritative register database for `dcn_3_0_2_offset.h` is not visible in the requested range, so this chunk cannot independently verify whether the numeric offsets are complete or correct.
