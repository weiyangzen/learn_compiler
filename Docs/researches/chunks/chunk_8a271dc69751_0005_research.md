# Chunk Research: chunk_8a271dc69751_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Line range: 10253-12821

## Scope

This chunk is a generated AMD DCN 3.1.2 register-offset header slice. It contains preprocessor constants only: register offset macros and matching `_BASE_IDX` macros used by AMDGPU display code to address MMIO registers.

There are no functions, structs, enums, storage objects, branches, loops, or executable statements in this range. The visible API is a large set of `#define` symbols named by hardware block and register. The chunk contains 2,385 `#define reg...` lines: 1,193 register offset macros and 1,192 visible `_BASE_IDX` macros. Every visible `_BASE_IDX` value in this range is `2`.

The requested range starts at the tail of the `DIG1` block, covers complete `DP2`/`DIG2`, `DP3`/`DIG3`, and `DP4`/`DIG4` display output blocks, then AFMT/DME/VPG instances 0-4, AUX instances 0-4, I2C and DIO/DCIO global blocks, UNIPHY instances 1-4, PWRSEQ instances 0-1, DSC instances 0-1, and the beginning of DSC instance 2. It ends on the offset macro for `regDSCC2_DSCC_RATE_CONTROL_BUFFER1_MAX_FULLNESS_LEVEL`; the matching `_BASE_IDX` and the rest of DSC2 are after the chunk.

## APIs And Data Defined

The exported API surface is the generated macro convention:

- `reg<REGISTER>` gives the register offset used by SOC15/DC register access helpers.
- `reg<REGISTER>_BASE_IDX` gives the register base selector paired with that offset.
- Address-block comments group related registers by generated hardware block and base address, but they are comments only.

Major register families visible in this chunk:

- Tail of `DIG1`: `regDIG1_FORCE_DIG_DISABLE` and its base index are visible, while the containing `dce_dc_dio_dig1_dispdec` block header and earlier DIG1 registers are before this chunk.
- `DP2`, `DP3`, and `DP4`: DisplayPort link and stream registers for link control, pixel format, MSA colorimetry/timing/VBID, video stream control, DPHY training/symbol/scrambler/CRC, fast training status, secondary packet controls, audio M/N, MST/MSE rate and slot allocation, HBR2 pattern controls, MSO, DSC, metadata transmission, ALPM, GSP8-GSP11, and double-buffer status.
- `DIG2`, `DIG3`, and `DIG4`: digital encoder/front-end registers for output CRC, clock/test/random patterns, FIFO status, HDMI control/status/audio/ACR/VBI/GC/infoframe/generic packet registers, AFMT state, back-end enable/control, TMDS controls, version, and forced disable.
- `AFMT0` through `AFMT4`: audio format/infoframe registers including VBI packet control, audio packet controls, audio info, IEC 60958 channel-status words, audio CRC, ramp controls, AFMT status, source control, and memory power.
- `DME0` through `DME4` and `VPG0` through `VPG4`: dynamic metadata and video packet generator controls/data/status, generic packet access/data, GSP frame/immediate update, ISRC access/data, MPEG info, and memory power.
- `DP_AUX0` through `DP_AUX4`: AUX channel control, software control/status/data, arbitration, interrupt control, LS data/status, DPHY TX/RX controls/status, GTC sync controls/status, and AUX PHY wake control.
- `DC_I2C`: DDC/I2C control, arbitration, interrupt/status, DDC1-DDC5 speed/setup/status, transaction slots, data, EDID detect control, and read-request interrupt.
- `DIO` global registers: scratch registers, memory power control/status, clock/power management controls, soft reset, generic interrupt message/clear, link A-D controls, stream encoder source selection, AUX selection, embedded panel control, audio clock gating, and secure-display control.
- `DC_PERFMON18`: display I/O performance counter control/state/current value and high/low counter registers.
- `DCIO` and `DCIO_CHIP`: DCIO reference clock/debug, PHY/reference clock controls, GPIO and mask/data/enables, DDC pads, link encoder routing, DP alt mode, HPD selection, DPHY bypass/debug, and PHY I2C control.
- `DCIO_UNIPHY1` through `DCIO_UNIPHY4`: generated reserved UNIPHY macro-control register ranges. These are exposed as numbered reserved offsets and should be treated as hardware ABI data even though field semantics are not described here.
- `PWRSEQ0` and `PWRSEQ1`: panel power sequencing controls, state/debug/timer registers, GPIO controls, reference divider, BLON/PANELON controls, static screen and physical-layer control, I2C control, and memory power control.
- `DSC0` and `DSC1`: DSC controller (`DSCC`), DSC controller interface (`DSCCIF`), DSC top, and DSC-local perfmon registers. The DSCC blocks include config/status/interrupt, PPS config 0-22, memory power, squared/max error readbacks, rate-buffer fullness, rate-control-buffer fullness, and debug-bus rotate registers.
- Start of `DSC2`: visible through `regDSCC2_DSCC_RATE_CONTROL_BUFFER1_MAX_FULLNESS_LEVEL` at line 12821; later DSCC2 registers and subblocks are outside the requested range.

The repeated instance offsets follow regular generated patterns. Examples include `regDP2_DP_LINK_CNTL` at `0x2308`, `regDP3_DP_LINK_CNTL` at `0x2408`, and `regDP4_DP_LINK_CNTL` at `0x2508`; similarly, AFMT/DME/VPG/DIG instance offsets advance by display-instance stride.

## Control Flow

There is no local runtime control flow or preprocessor conditional flow inside this range. The only ordering is generated register-map order:

1. Finish the already-open DIG1 block.
2. Define repeated DP/DIG instance blocks for display outputs 2-4.
3. Define AFMT, DME, and VPG instances 0-4.
4. Define AUX, I2C, DIO, DCIO, DCIO chip, and UNIPHY blocks.
5. Define panel power-sequencer blocks.
6. Define DSC0, DSC1, and the first part of DSC2.

Runtime control flow lives in consumers that include this header, select a DCN 3.1.2 register map, and pass these constants into register read/write helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate C objects, take locks, call helpers, or touch hardware.

The constants indirectly affect display hardware state when consumer code uses them for MMIO access. Offsets in this chunk participate in:

- DP link bring-up, link training, stream enablement, MST/MSE allocation, DSC-over-DP configuration, secondary packet transmission, audio timing, and link diagnostics.
- HDMI/DVI-style DIG programming, including TMDS controls, HDMI packets, generic packets, audio packets, CRC/test pattern handling, and encoder disable/enable paths.
- AUX and DDC/I2C transactions used for EDID, DPCD, sink control, and hotplug-related flows.
- Global DIO/DCIO state, including clocks, resets, GPIO/DDC/HPD routing, PHY controls, and UNIPHY register access.
- Panel power sequencing and backlight/panel timing through PWRSEQ blocks.
- DSC compression setup, PPS register programming, DSC status/error readback, and DSC performance monitoring.

Because these are offset macros rather than field masks, correct operation also depends on matching field definitions in the companion shift/mask header. A correct field mask applied to the wrong offset is still a hardware programming bug.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h` supplies bit shift/mask definitions for registers whose offsets are declared here.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c` include `dcn/dcn_3_1_2_offset.h` directly.
- AMDGPU/DC register access macros depend on the `reg...` and `_BASE_IDX` pairing to form register descriptors and select the proper SOC15 base segment.
- SOC/IP base address data outside this header supplies the actual base selected by `_BASE_IDX`; this chunk only supplies per-register offsets and the numeric base index.
- Hardware register database generation is an external dependency. The source tree does not prove that a generated offset matches silicon documentation.

## Risks And Invariants

- This is hardware ABI metadata. Manual edits can compile cleanly while causing writes or reads to target the wrong register.
- The generated one-to-one pairing between `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` is a key invariant. This chunk has one visible boundary split at the end: `regDSCC2_DSCC_RATE_CONTROL_BUFFER1_MAX_FULLNESS_LEVEL` appears without its `_BASE_IDX` because the pair continues on line 12822.
- All visible `_BASE_IDX` values are `2`. Changing an individual base index would redirect a register access to a different base segment even if the offset value were unchanged.
- Repeated DP/DIG/AFMT/DME/VPG/AUX/UNIPHY/DSC instance blocks are highly similar. Instance-number or stride mistakes are easy to miss in review and can route operations to the wrong encoder, AUX channel, PHY, packet generator, or DSC engine.
- Global DIO/DCIO registers are not isolated to one display pipe. Wrong offsets in clock, reset, GPIO, DDC, HPD, PHY, or routing controls could affect multiple outputs.
- AUX and I2C registers are used for sink discovery and link management. Incorrect offsets can break EDID/DPCD transactions, hotplug handling, or link training support.
- DSC PPS, rate-control, and error/status registers must remain synchronized with DSC programming code and the matching masks. Bad offsets can produce invalid compressed streams or misleading diagnostics.
- `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` names do not describe field-level semantics. Their reserved naming increases the risk that consumers need undocumented hardware knowledge or companion masks to use them safely.
- Macro namespace is global after inclusion. Including incompatible ASIC-family offset headers in the same translation unit can cause duplicate definitions or accidental use of the wrong ASIC's offsets.

## Unresolved Cross-Chunk References

- The containing `dce_dc_dio_dig1_dispdec` block for `regDIG1_FORCE_DIG_DISABLE` begins before line 10253; earlier DIG1 HDMI/TMDS/DIG registers are outside this chunk.
- The first complete address-block comment inside the range is `dce_dc_dio_dp2_dispdec` at line 10257, so any block-level summary for the initial DIG1 tail needs the prior chunk.
- `regDSCC2_DSCC_RATE_CONTROL_BUFFER1_MAX_FULLNESS_LEVEL_BASE_IDX` is immediately after the requested range at line 12822, followed by the rest of the DSCC2 block, DSCCIF2, DSC_TOP2, DC_PERFMON21, and later HPO blocks.
- File-level context such as the include guard, license header, earlier register families, later register families, and final `#endif` are outside this chunk.
- Field widths, access semantics, write-one-clear behavior, status-only fields, and reserved-bit rules require `dcn_3_1_2_sh_mask.h` and hardware documentation.
- Actual sequencing, polling, delays, locking, and error handling for DP, HDMI/DIG, AUX/I2C, DCIO, PWRSEQ, and DSC programming live in consumer driver code, not in this offset-only header slice.
