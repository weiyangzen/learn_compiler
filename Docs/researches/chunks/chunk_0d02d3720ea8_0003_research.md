# Chunk Research: chunk_0d02d3720ea8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 5266-7878

## Scope And Role

This chunk is a generated AMD DCN 3.5.1 ASIC register-offset header segment. It contains preprocessor constants only: each visible hardware register macro is paired with a matching `_BASE_IDX` macro, and every `_BASE_IDX` value in this range is `2`.

The chunk starts in the middle of the DPP2 CNVC configuration block, then covers the remaining DPP2 display pipe register groups, a full DPP3 display pipe register set, OPP output-pixel-processing blocks for pipes 0-3, OPTC/OTG timing blocks for instances 0-3, DIO I2C/misc/HPD blocks, DIO perfmon registers, and DP AUX instances 0-3 plus the beginning of AUX4. It defines 1,189 register offsets and 1,189 matching base-index constants.

## APIs And Register Surface

- The public API surface is the macro namespace consumed by AMDGPU DC/DCN register tables, register-list macros, and MMIO read/write helper code. There are no C functions, types, variables, or executable statements.
- DPP2 continuation:
  - `regCNVC_CFG2_*` continuation for color key blue, alpha LUT, pre-dealpha, pre-CSC matrices A/B, coefficient format, pre-degamma, and pre-realpha.
  - `regCNVC_CUR2_*` cursor color/control/scale-bias registers.
  - `regDSCL2_*` scaler, tap, filter ratio/init, recout, line-buffer, memory power, and output-buffer controls.
  - `regCM2_*` color-management controls, post-CSC, gamut remap, bias, gamma correction LUT/RAM controls, output CSC, dealpha, degamma, regamma LUT/RAM controls, debug index/data, and power/debug registers.
  - `regDC_PERFMON13_*` DPP2 perfmon counter/control/value registers.
- DPP3 complete visible pipe set:
  - `regDPP_TOP3_*`, `regCNVC_CFG3_*`, `regCNVC_CUR3_*`, `regDSCL3_*`, `regCM3_*`, and `regDC_PERFMON14_*`.
  - These mirror the DPP2 families with instance suffix `3` and base address `0x1104` for DPP-local blocks, plus perfmon base `0x4994`.
- OPP pipe blocks:
  - `regFMT0_*` through `regFMT3_*` for clamp, dynamic expansion, bit depth, control, CRC, and 4:2:2 formatting.
  - `regDPG0_*` through `regDPG3_*` for display pattern generator control/status.
  - `regOPPBUF0_*` through `regOPPBUF3_*` output buffer controls.
  - `regOPP_PIPE0_*` through `regOPP_PIPE3_*` pipe control.
  - `regOPP_PIPE_CRC0_*` through `regOPP_PIPE_CRC3_*` CRC controls/results.
  - `regOPP_TOP_*`, `regOPP_ABM_CONTROL`, `regDSCRM0_*` through `regDSCRM3_*`, and `regDC_PERFMON16_*`.
- OPTC/OTG blocks:
  - `regODM0_*` through `regODM3_*` ODM input/global/mux control registers.
  - `regOTG0_*` through `regOTG3_*` timing-generator register groups, including totals, blanking, sync, vertical/horizontal timing, control, interrupts, status, CRC, test pattern, stereo, force-count, global swap-lock, dynamic refresh, master update lock, underflow, frame count, vline controls, manual flow control, 3D structure, and spare registers.
  - `regGSL_SOURCE_SELECT`, `regODM_MEM_PWR_CTRL`, `regOPTC_CLOCK_CONTROL`, `regOPTC_INPUT_CLOCK_CONTROL`, and `regOPTC_MISC_SPARE_REGISTER`.
  - `regDC_PERFMON17_*` OPTC perfmon registers.
- DIO blocks:
  - `regDC_I2C_*` DDC/I2C control, arbitration, software status/data, setup, speed, interrupt, and read-request registers.
  - `regDIO_*` status, stream encoder source select, PHY control/status, CRC, DFT, FEC status, and link control registers.
  - `regHPD0_*` through `regHPD4_*` hot-plug detect interrupt/status/filter registers.
  - `regDC_PERFMON18_*` DIO perfmon registers.
  - `regDP_AUX0_*` through `regDP_AUX3_*` complete AUX channel control/status/data/DPHY/GTC/wake register groups.
  - `regDP_AUX4_*` begins at `AUX_CONTROL` and reaches only `AUX_DPHY_RX_CONTROL0` before the chunk ends.

## Control Flow

There is no runtime control flow. The only structure is declaration order:

1. Register block comments name the hardware address block and base address.
2. Register offset macros are listed in increasing offset order within each block.
3. Each register macro is immediately followed by its `_BASE_IDX` macro.
4. Repeated hardware instances use identical register-family layouts with different instance suffixes and offset ranges.

Any operational flow, such as programming DPP color conversion before scaling or using AUX status after issuing an AUX transaction, is outside this header and belongs to driver code that consumes these macros.

## State And Data Effects

- This header segment mutates only the preprocessor namespace. It introduces `reg...` and `reg..._BASE_IDX` constants.
- All visible `_BASE_IDX` definitions are `2`, so consumers must combine these offsets with the same base-index selector used by surrounding DCN 3.5.1 register tables.
- Register offsets are numeric constants, not byte addresses by themselves. The exact interpretation depends on AMDGPU register access helpers and the base-index/address translation tables outside this chunk.
- The repeated instance layout is a key invariant:
  - OPP pipe base addresses progress by `0x168` for pipe instances 0-3.
  - ODM base addresses progress by `0x40`.
  - OTG base addresses progress by `0x200`.
  - HPD base addresses progress by `0x20`.
  - DP AUX base addresses progress by `0x70`.

## Dependencies

- Consuming code needs this header included through the AMDGPU/DCN ASIC register include chain; this chunk provides only offsets, not field masks, shifts, or semantic enums.
- Bitfield definitions for these registers are expected in companion mask/shift headers, likely named for the same DCN 3.5.1 register block.
- Runtime access depends on AMDGPU/DC register helper macros/functions that map `regFOO` plus `regFOO_BASE_IDX` into MMIO addresses.
- Hardware semantics depend on DCN display IP blocks: DPP/CNVC/DSCL/CM, OPP/FMT/DPG/CRC/DSCRM, OPTC/ODM/OTG/GSL, DIO/I2C/HPD/DP AUX, and DC perfmon.
- The generated offsets depend on the ASIC register database used to produce `dcn_3_5_1_offset.h`; manual edits would risk drifting from the hardware spec.

## Risks And Invariants

- This chunk starts mid-block with `regCNVC_CFG2_COLOR_KEYER_BLUE`; the `CNVC_CFG2` block header and earlier registers are in the previous chunk. Treating this as a complete CNVC_CFG2 inventory would miss pixel format, alpha/keyer control, and red/green/alpha keyer registers.
- This chunk ends mid-block in `regDP_AUX4_*`; later AUX4 status, GTC sync, and wake-control definitions are outside this range.
- The offset/base-index pair invariant is important. Adding, removing, or renaming only one side of a pair would break register-list macros that expect both names.
- Instance suffixes are semantically meaningful. For example, `regOTG2_*` is not interchangeable with `regOTG3_*` even when the register family names match.
- These are low-level hardware constants. A wrong hex value can silently redirect reads/writes to unrelated registers, causing display bring-up failures, hotplug/AUX failures, color/scaler corruption, or difficult-to-debug perfmon results.
- Because this file is generated, local formatting and ordering should remain mechanically consistent with adjacent chunks. Hand-maintained abstractions should be built in consuming code, not in this offset header.
- The chunk includes many repeated names differing only by instance number and register suffix; automated analysis should avoid collapsing them as duplicates.

## Unresolved Cross-Chunk References

- Previous lines define the start of `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`, including the block comment/base address and the first `regCNVC_CFG2_*` registers.
- Later lines complete `dce_dc_dio_dp_aux4_dispdec` and likely continue with additional DP AUX/DIO register instances or subsequent hardware blocks.
- Companion mask/shift definitions are outside this chunk, so field-level meanings for controls, status bits, interrupt bits, and LUT formats are unresolved here.
- Driver code that consumes these macros is outside this file; this chunk does not show which registers are programmed during boot, modeset, color management, hotplug, AUX transactions, or perfmon collection.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.
