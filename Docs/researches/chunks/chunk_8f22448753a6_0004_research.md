# Chunk Research: chunk_8f22448753a6_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 7722-10378

## Scope

This chunk is a generated register-offset header slice for AMD DCN 3.0.0 display hardware. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or executable statements.

The requested range starts inside the `dce_dc_dpp5_dispdec_cm_dispdec` address block, whose block comment and base address (`0x1c5c`) appear before this chunk. It ends inside the `dce_dc_dio_dp_aux2_dispdec` address block before that AUX block's final `AUX_PHY_WAKE_CNTL` register, which is outside this chunk.

Within the requested lines there are 2,397 `#define` lines: 1,198 visible register-offset macros, 1,199 visible `_BASE_IDX` macros, and one leading `_BASE_IDX` macro whose paired register-offset macro is in the previous chunk. Every visible `_BASE_IDX` value in this range is `2`.

## APIs And Data Defined

- The chunk contributes public preprocessor macro names for register addressing. Each normal macro has the form `mm<unit>_<register>` and expands to a hexadecimal register offset; each companion macro has the form `mm<unit>_<register>_BASE_IDX` and expands to the register base-index selector.
- Line 7722 is the trailing base-index define for `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G`, whose offset definition is before the requested range.
- The first complete register-offset macro visible in this chunk is `mmCM5_CM_BLNDGAM_RAMA_END_CNTL1_R` at offset `0x14af`; the last complete register-offset macro visible is `mmDP_AUX2_AUX_GTC_SYNC_STATUS` at offset `0x1f99`.
- The macro families covered here are:
  - DPP5 color-management registers (`mmCM5_*`) for blend gamma RAM A/B tail entries, HDR multiplier coefficient, memory power control/status, dealpha/coefficient format, shaper LUT/RAM A/B tables, 3D LUT mode/data/read-write controls, output normalization/offset, and test/debug index/data.
  - DPP5 performance monitor `mmDC_PERFMON17_*`.
  - OPP/FMT pipeline instances 0-5 (`mmFMT0_*` through `mmFMT5_*`) for clamp components, dynamic expansion, bit depth, dither seeds, clamp control, side-by-side stereo, 4:2:0 memory mapping, and 4:2:2 control.
  - Display pattern generator instances 0-5 (`mmDPG0_*` through `mmDPG5_*`) for pattern control, ramp control, dimensions, RGB/YUV color values, offset segment, and status.
  - OPP buffer instances 0-5 (`mmOPPBUF0_*` through `mmOPPBUF5_*`), OPP pipe control instances 0-5, and OPP pipe CRC instances 0-5.
  - OPP top-level controls (`mmOPP_TOP_CLK_CONTROL`, `mmOPP_ABM_CONTROL`) and DSC forward-routing macros (`mmDSCRM0_*` through `mmDSCRM5_*`).
  - OPP performance monitor `mmDC_PERFMON18_*`.
  - OPTC input/ODM instances 0-5 (`mmODM0_*` through `mmODM5_*`) for input global control, data source/format, bytes per pixel, width, input clock, memory config, and spare register.
  - OTG timing generator instances 0-5 (`mmOTG0_*` through `mmOTG5_*`) for horizontal/vertical timing, triggers, flow, stereo, counters, snapshots, interrupts, update locks, blank data, CRC windows/results, static screen, 3D structure, global sync lock, master update, DRR timing, DTO constants, request control, DSC start position, pipe update status, and spare register.
  - OPTC miscellaneous globals for DWB/GSL source select, OPTC/ODM clock and memory power controls/status, and spare register.
  - OPTC performance monitor `mmDC_PERFMON19_*`.
  - DIO I2C/DDC controller registers (`mmDC_I2C_*`) for control, arbitration, interrupts/status, DDC1-DDC6 hardware status, per-DDC speed/setup, transaction slots, data, EDID detect, and read-request interrupt.
  - DIO miscellaneous registers (`mmDIO_*`, `mmDIG_SOFT_RESET`) for scratch registers, memory power, clock control, power management, soft reset, HDMI RX status timer, and generic interrupt message/clear.
  - HPD instances 0-5 (`mmHPD0_*` through `mmHPD5_*`) for HPD interrupt status/control, HPD control, fast training, and toggle filtering.
  - DIO performance monitor `mmDC_PERFMON20_*`.
  - DP AUX instances 0-2, with AUX0 and AUX1 complete in this chunk and AUX2 partial.

## Control Flow

There is no runtime control flow in this chunk. The "flow" is compile-time textual substitution:

- C source files include this offset header, either directly or through generated register-list headers.
- Driver register tables or accessor macros refer to names such as `mmOTG0_OTG_CONTROL` and the paired `mmOTG0_OTG_CONTROL_BASE_IDX`.
- The compiler replaces those names with numeric offsets/base indices; runtime MMIO read/write helpers then use the resulting address data.

The repeated instance layout is an important structural pattern. FMT/DPG/OPPBUF/OPP pipe/CRC, ODM, OTG, HPD, and AUX blocks are emitted as per-instance macro sets with predictable offset progressions. Consuming code can rely on generated per-instance tables, but this header itself does not compute instance offsets.

## State And Data Effects

- The header has no writable state and performs no hardware access by itself.
- The constants map driver operations to hardware register locations. Incorrect values would affect display state indirectly through consumers that program color management, output formatting, timing generation, DisplayPort AUX/I2C/HPD handling, memory power, performance counters, CRC capture, or clock/power controls.
- The visible register families correspond to mutable hardware state: LUT contents and indices, power-control/status registers, timing generator counters/status, interrupt controls, CRC results, DDC/AUX transaction state, HPD status, and performance counter values.
- All visible base-index macros use base index `2`, so this chunk is consistently within the same register-base selector domain used by these DCN display blocks.

## Dependencies

- This file depends on C preprocessor inclusion order and its header guard from the top of `dcn_3_0_0_offset.h`; those guard lines are outside the requested range.
- Semantic interpretation of bit fields is not in this file. The corresponding mask/shift definitions are expected in sibling generated headers for DCN 3.0.0 register masks/shifts.
- Runtime use depends on AMDGPU/DC register access helpers and generated register-list structures that pair `mm...` offset macros with `_BASE_IDX` macros.
- The macro naming and address-block comments encode dependencies on the hardware register specification used to generate this file. Manual edits would need to preserve alignment with that source specification and with other generated DCN 3.0.0 headers.

## Risks And Invariants

- The chunk boundaries split address blocks. The opening DPP5 CM block begins before line 7722, and the DP AUX2 block continues after line 10378. Treating this chunk as an independently compilable C fragment would be wrong.
- Line 7722 is a dangling `_BASE_IDX` line without its paired offset macro in this range. Similarly, `mmDP_AUX2_AUX_GTC_SYNC_STATUS_BASE_IDX` is visible at the end, but the following `mmDP_AUX2_AUX_PHY_WAKE_CNTL` pair is outside the range.
- Positional and naming consistency are critical. Many consumers generate per-instance register tables by name pattern; changing `0`-through-`5` instance names or only one member of an offset/base-index pair can silently misaddress hardware.
- Offsets are dense but not always strictly contiguous. For example, some blocks skip reserved offsets. Validation should compare against the hardware-generated source rather than infer missing registers from arithmetic alone.
- Duplicate-looking performance monitor register shapes (`PERFCOUNTER_CNTL`, `PERFMON_CNTL`, `CVALUE_LOW`, `HI`, `LOW`) appear under different monitor numbers. These are distinct hardware blocks, not accidental duplicate definitions.
- Because this is an offset header, the numeric values have high blast radius: a single wrong macro can route an MMIO write to an unrelated display register.

## Unresolved Cross-Chunk References

- The start of the `dce_dc_dpp5_dispdec_cm_dispdec` block and the paired offset for the leading `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G_BASE_IDX` line are before this chunk.
- Earlier DPP5 CM registers for post-CSC, gamut remap/correction, and the beginning of blend gamma RAM A are outside this range.
- Later DP AUX2 registers, including `mmDP_AUX2_AUX_PHY_WAKE_CNTL`, plus AUX3-AUX5 and later DIO/DIG/VPG/AFMT blocks, are outside this range.
- Bit-field masks, shifts, reset values, and access permissions for all registers named here are in other generated files or hardware documentation, not in this offset chunk.
- Actual call sites that use these macros to build register tables or perform MMIO accesses are outside this header slice.
