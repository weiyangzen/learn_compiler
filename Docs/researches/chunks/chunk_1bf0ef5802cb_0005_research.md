# Chunk Research: chunk_1bf0ef5802cb_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 10285-12827

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 register-offset header. It contains preprocessor-only register address definitions for AMD display I/O and DCIO blocks, with each visible register normally represented by a pair of macros: `reg<name>` for the register offset and `reg<name>_BASE_IDX` for the base-address segment selector.

The requested range starts inside the `dce_dc_dio_dp1_dispdec` address block at `regDP1_DP_SEC_FRAMING4` and ends inside the `dce_dc_dcio_dcio_uniphy5_dispdec` address block at `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32`. It does not include the file's include guard, earlier display blocks, the beginning of DP1, the remainder of UNIPHY5, or the closing `#endif`.

The visible content has 2,391 `#define reg...` lines: 1,196 offset macros and 1,195 `*_BASE_IDX` macros. The one-count difference is caused by the range ending after `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32` but before its `*_BASE_IDX` companion.

## APIs And Data Defined

- The API surface is a generated macro set consumed by AMD display driver register-table code. This chunk defines symbolic register offsets, not functions, structs, enums, or executable logic.
- All visible `*_BASE_IDX` values are `2`, so these definitions target the same generated base segment index even though the address-block comments show different per-instance base addresses.
- DP/DIG instance coverage includes the tail of `DP1`, complete `DIG1`, complete `DP2`, complete `DIG2`, complete `DP3`, complete `DIG3`, complete `DP4`, and complete `DIG4`.
- AFMT/DME/VPG coverage includes complete instance blocks for `AFMT0..AFMT4`, `DME0..DME4`, and `VPG0..VPG4`.
- AUX and DDC/I2C coverage includes complete `DP_AUX0..DP_AUX4`, `DC_I2C_*`, DIO scratch/link-control, and DC perf monitor 18 blocks.
- DCIO coverage includes generic DCIO registers, GPIO/DDC/HPD/AUX pad controls, complete `UNIPHY0..UNIPHY4` reserved macro-control offset ranges, and the beginning of `UNIPHY5`.

Major register families visible in the chunk include:

- DisplayPort stream/link registers: `DP_LINK_CNTL`, pixel format, MSA timing/colorimetry, video timing/N/M, DPHY training/scrambler/CRC, secondary data packets, audio `M/N`, MST/MSE slot allocation, MSO/DSC, ALPM, and GSP controls.
- DIG/HDMI/TMDS front-end and back-end registers: DIG CRC/test/FIFO status, HDMI metadata/audio/ACR/VBI/infoframe/generic-packet controls, AFMT gateway control, TMDS control characters, sync patterns, DC balancing, version, and force-disable controls.
- AFMT audio packet/infoframe registers: VBI packet control, audio packet controls, audio info, IEC 60958 words, audio CRC, ramp controls, status, source control, interrupt status, and memory power controls.
- DME/VPG packet blocks: DME control/memory control and VPG generic, AVI, gamut, vendor-specific, HDR, SPD, and MPEG info packet registers.
- AUX/I2C and GPIO/pad registers: DP AUX transaction controls, software data, interrupt control, PHY wake control, DDC I2C setup/speed/transaction/request/status, GPIO generic/DDC/GENLK/HPD/power-sequence/pad-strength controls, and AUX pad controls.
- DCIO/UNIPHY registers: generic DCIO controls, ref clock, UNIPHY A-G link/channel crossbar controls, write-command delay, pin straps, intercept state, GSL pad controls, soft reset, and reserved UNIPHY macro-control offset windows.

## Control Flow

There is no runtime control flow in this range. The macros affect control flow only indirectly when display driver code expands symbolic register names into MMIO addresses.

The typical consuming flow is:

1. DCN 3.1.6 display resource or hardware-block code includes this offset header and the matching `dcn_3_1_6_sh_mask.h` field/mask header.
2. Register-list macros or per-block register structs paste a symbolic register token into `reg<name>` and `reg<name>_BASE_IDX`.
3. Register access helpers combine the selected base segment with the offset macro to produce an MMIO address.
4. Runtime code reads, writes, or updates the computed address to configure DP/HDMI links, audio packets, AUX/DDC transactions, GPIO/HPD pads, DCIO reset/clock state, or UNIPHY link routing.

Because the chunk is a generated offset map, ordering is not executable control flow. Its order does, however, show repeated instance patterns and helps consumers/generators keep instance register tables aligned.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Consuming code uses these constants to address mutable hardware state in display output pipelines, including DP stream setup, HDMI/TMDS packet generation, AFMT audio formatting, AUX/DDC communication, GPIO/HPD state, DCIO clock/reset state, UNIPHY lane routing, and display performance counters.
- The paired `reg...` and `reg..._BASE_IDX` values are inseparable address-calculation data. A correct offset with the wrong base index can still target the wrong MMIO region.
- Repeated instance blocks are offset-strided: for example complete `DP2`, `DP3`, and `DP4` DP blocks use matching register families at offsets around `0x2308`, `0x2408`, and `0x2508`; complete `DIG1..DIG4` blocks use matching families around `0x218b`, `0x228b`, `0x238b`, and `0x248b`.
- The UNIPHY reserved macro-control windows are consecutive offset ranges per instance. `UNIPHY0..UNIPHY4` each expose reserved entries `0..57`; `UNIPHY5` is only partially visible here.

## Dependencies

- This file is a generated ASIC register contract for DCN 3.1.6. It depends on matching generated base-address data and register-access helper macros elsewhere in the AMDGPU display driver.
- The matching bitfield and mask definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`; this chunk supplies only offsets and base indexes, not field semantics.
- Consumers commonly depend on token-pasting conventions: exact `reg` prefix, instance number placement, register stem, and `_BASE_IDX` suffix must be preserved.
- Runtime access depends on AMD display MMIO helpers and register-table initializers in `drivers/gpu/drm/amd/display`, which are outside this chunk.
- Hardware-level semantics come from DCN/DIO/DCIO display IP definitions; comments in this chunk identify address blocks and base addresses but do not explain bit behavior.

## Risks And Invariants

- The range is not syntactically or semantically complete as a standalone header slice. It starts after the beginning of `DP1` and ends before the `BASE_IDX` macro for `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32`.
- Exact numeric fidelity is the key invariant. Any changed offset or base index can silently redirect MMIO to the wrong register.
- Offset/base-index macro pairs must remain paired. The final visible offset macro's missing base-index macro is a chunk-boundary artifact, not necessarily a source error.
- Instance numbering is part of the API. Copying a `DP3`, `DIG4`, `AFMT2`, `VPG1`, or `UNIPHY5` name or value into the wrong instance can compile while programming the wrong hardware block.
- Repeated block shapes are intentional. DP, DIG, AFMT, DME, VPG, AUX, and UNIPHY instance blocks repeat with predictable naming and offset strides, so duplicate-looking patterns should not be treated as accidental duplication without checking the instance prefix.
- Several registers are control, interrupt, reset, or power-related (`DCIO_SOFT_RESET`, GPIO pad controls, AFMT memory power, AUX wake control, force-disable controls). Incorrect offsets in this chunk can affect link bring-up, hotplug/DDC behavior, audio metadata, or display output stability.
- Reserved UNIPHY macro-control names do not reveal field semantics. Their reserved naming increases the risk of mistaken manual edits because correctness depends on the generated hardware map rather than descriptive names.

## Unresolved Cross-Chunk References

- The beginning of the `DP1` block, including its link, stream, DPHY, and early secondary-data registers, is before line 10285.
- The `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32_BASE_IDX` macro and the rest of `UNIPHY5` reserved entries are after line 12827.
- The header guard, earlier DCN 3.1.6 offset blocks, later offset blocks, and final `#endif` are outside this chunk.
- Field masks, shifts, and bit-level semantics are outside this chunk in the matching `dcn_3_1_6_sh_mask.h` and related generated headers.
- The driver code that builds register tables and performs MMIO reads/writes is outside this chunk, so this report cannot verify which of the visible macros are referenced by each DCN 3.1.6 runtime path.
- The generator or authoritative register database for these offsets is not visible, so the source of address gaps, reserved ranges, and instance base-address choices remains external.
