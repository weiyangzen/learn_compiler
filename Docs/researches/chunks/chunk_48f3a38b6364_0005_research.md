# Chunk Research: chunk_48f3a38b6364_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`  
Line range: 10379-12954

## Scope

This chunk is part of a generated AMD DCN 3.0 register offset header. It contains C preprocessor constants for display hardware register offsets and their register-base segment indices. There are no functions, structs, enums, executable statements, or inline algorithms in this line range.

The range begins at the tail of the `dce_dc_dio_dp_aux2_dispdec` address block, starting with `mmDP_AUX2_AUX_PHY_WAKE_CNTL`, then covers complete blocks for DP AUX3-AUX5, DIO/DIG/DP stream encoder instances 0-5, DCIO control and chip-level blocks, complete DSC0 blocks, and the beginning of DSC1 DSCC PPS configuration registers. The range ends mid-pair at `mmDSCC1_DSCC_PPS_CONFIG14`; its `_BASE_IDX` define is on the next line outside this chunk.

Within the requested lines there are 2,411 `#define` directives: 1,206 register offset macros and 1,205 `_BASE_IDX` macros. The offset values span `0x1f9e` through `0x3078`, and all `_BASE_IDX` macros visible in this chunk use base index `2`.

## APIs And Data Surface

The exposed "API" is a macro namespace consumed by AMD display resource construction code. Each hardware register is represented by a pair:

- `mm<REGISTER_NAME>` gives a register offset.
- `mm<REGISTER_NAME>_BASE_IDX` selects a DCN base segment used by consumers to build absolute MMIO addresses.

Important macro families visible here include:

- DP AUX channel register offsets: tail of `DP_AUX2`, then complete `DP_AUX3`, `DP_AUX4`, and `DP_AUX5` blocks. These define AUX control, software control/status/data, low-speed status/data, DPHY TX/RX controls and status, GTC sync controls/status, and PHY wake control.
- Per-DIG video/audio packet generator blocks for instances 0-5: `VPGn_VPG_GENERIC_PACKET_ACCESS_CTRL`, `VPG_GENERIC_PACKET_DATA`, frame/immediate update controls, generic status, memory power, ISRC access/data, and MPEG info registers.
- Per-DIG AFMT blocks for instances 0-5: VBI/audio packet controls, audio info registers, IEC 60958 channel status registers, CRC/ramp/status/audio source controls, infoframe controls, interrupt status, and memory power.
- Per-DIG DME blocks for instances 0-5: `DMEn_DME_CONTROL` and `DMEn_DME_MEMORY_CONTROL`.
- Per-DIG stream encoder blocks for instances 0-5: `DIGn_*` registers for FE control, CRC, FIFO status, BE enable, source selection, HDMI/DP control/status, audio and VBI packet controls, test/debug controls, memory power, and formatter state.
- Per-DP stream/link blocks for instances 0-5: `DPn_*` registers for DP VID/audio stream control, Main Stream Attribute values, VBID, SEC/audio packet control, CRC, MSE rate/update controls, DP debug, MST timing, DPHY/PHY pattern registers, and legacy PHY-control aliases.
- DCIO/global link-control groups: `DCIO_*`, `DC_GPIO_*`, `PHY_*`, `UNIPHY[A-F]_*`, `LVTMA_*`, `BL1_*`, `BL_PWM_*`, and AUX/I2C pad control/status registers.
- DSC register offsets: complete DSC0 top, DSCCIF0, DSCC0, and DC_PERFMON21 blocks; DSC1 top and DSCCIF1; and DSCC1 through `DSCC_PPS_CONFIG14`.

The main external macro consumers are the AMD display resource macros in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.c`. That code includes this header and combines values through macros like `SR`, `SRI`, and `SRI2`, which expand roughly to `BASE(mm..._BASE_IDX) + mm...`. For example, `VPG_DCN3_REG_LIST(id)`, `AFMT_DCN3_REG_LIST(id)`, `DCN2_AUX_REG_LIST(id)`, and `DSC_REG_LIST_DCN20(id)` all rely on macro names defined in this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is preprocessor substitution.

The logical flow is generated-data ordering:

1. Finish the DP AUX2 address block with its PHY wake register.
2. Emit repeated DP AUX blocks for AUX3-AUX5.
3. For each DIO digital instance 0-5, emit VPG, AFMT, DME, DIG, and DP register offset groups.
4. Emit shared DCIO/DCIO-chip register groups for link clocks, GPIO, PHY/UNIPHY, backlight, and AUX/I2C pads.
5. Emit DSC0 top/interface/compressor/performance-monitor groups.
6. Begin DSC1 top/interface/compressor groups and stop inside the DSCC1 PPS register sequence.

Runtime read/write ordering is determined elsewhere by the display driver. This header only provides register addresses that those routines use when programming hardware.

## State And Ownership

The chunk defines immutable compile-time constants. It owns no memory, no objects, no locks, and no hardware state by itself.

The hardware state represented by these offsets is grouped by display instances:

- DIO/DIG/DP/AUX/VPG/AFMT/DME instances are indexed per output path, with instance numbers encoded directly in macro names such as `DIG3`, `DP3`, `VPG3`, and `AFMT3`.
- DCIO, PHY, UNIPHY, LVTMA, backlight, and GPIO macros represent shared or link-level control surfaces rather than stream-local state.
- DSC0 and DSC1 macros represent display stream compression engines. DSC0 is complete in this chunk; DSC1 is partial and continues in the next chunk.

Every visible base-index macro maps to base index `2`, so consumers depend on `DCN_BASE__INST0_SEG2` being the correct base segment when they add these offsets. The offset-only macro and its `_BASE_IDX` companion must remain aligned; generated pairs are the unit of correctness.

## Dependencies

Direct dependencies are preprocessor-level rather than include-level within the chunk:

- The header guard and SPDX/license context are outside this chunk at the top of the file.
- Consumers need the DCN base macros, especially `DCN_BASE__INST0_SEG2`, from ASIC/IP base-offset headers included by resource code.
- Consumers also need `dcn_3_0_0_sh_mask.h` for field masks/shifts matching these register names.
- Resource setup in `dcn30_resource.c` uses this header to populate static register tables for VPG, AFMT, stream encoders, AUX, link encoders, DSC, DIO, and related components.
- Component headers such as `dcn30_vpg.h`, `dcn30_afmt.h`, DIO/link-encoder headers, AUX headers, and `dsc/dcn20/dcn20_dsc.h` define register-list macros and structs whose field names must match these generated `mm...` constants.

The macro names are also mirrored across nearby ASIC-version headers, including DCN 2.x and DCN 3.0.x offset headers. Similar names do not imply identical availability or values across versions.

## Risks And Edge Cases

- The chunk boundaries split logical register groups. The first two lines belong to the previous AUX2 block; the final line starts a DSCC1 register pair whose `_BASE_IDX` is outside the requested range.
- Any manual change to an offset or base index can silently redirect MMIO access to the wrong register. The generated format gives little local validation beyond compilation.
- Missing or mismatched `_BASE_IDX` companions are high risk because resource macros assume paired names. This chunk has one fewer `_BASE_IDX` than offset macro only because the requested range stops before `mmDSCC1_DSCC_PPS_CONFIG14_BASE_IDX`.
- Many blocks are repeated per instance with predictable offsets. Copy/paste or generator defects could compile while mapping one instance to another's register space.
- The `dce_dc_dio_dig4_afmt_afmt_dispdec` address-block comment appears without an adjacent `// base address:` comment in this chunk, unlike neighboring AFMT blocks. This may be a generator/comment irregularity rather than a behavioral issue, but merged research should compare surrounding chunks or the source generator if documenting address-block metadata.
- Field masks and shifts are not in this file. A register offset can be present here while field-level programming still depends on matching definitions in the corresponding `_sh_mask.h` header.
- The visible register set includes aliases and legacy-looking names such as `DP_DPHY_*`, `UNIPHY*`, `LVTMA_*`, and backlight/PWM controls; consumers must use the correct block-specific list macros rather than infer semantics from name prefixes alone.

## Unresolved Cross-Chunk References

- The full `dce_dc_dio_dp_aux2_dispdec` block starts before line 10379; only `mmDP_AUX2_AUX_PHY_WAKE_CNTL` and its base index are visible here.
- The DSC1 DSCC block continues after line 12954 with `mmDSCC1_DSCC_PPS_CONFIG14_BASE_IDX`, later PPS registers, memory power, error/status counters, and debug registers.
- The top-level include guard, license, and earliest address blocks are outside this chunk.
- Field masks and shifts for all register names are in `dcn_3_0_0_sh_mask.h`, outside this source file and outside this chunk.
- The actual runtime behavior of AUX transactions, AFMT audio setup, VPG packet programming, DP stream programming, DCIO control, and DSC setup is implemented in AMD display driver `.c` files. This chunk only provides the numeric address constants those routines consume.
