# Chunk Research: chunk_b9c9745e6cb5_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 10259-12839

## Scope

This chunk is a generated AMD DCN 3.6.0 register-offset header slice. It contains only preprocessor `#define` constants for hardware register offsets and their matching `_BASE_IDX` selectors; there are no C functions, structs, variables, or executable statements in the requested range.

The range starts inside the `dce_dc_dio_dp2_dispdec` address block at the `_BASE_IDX` companion for `regDP2_DP_DPHY_CRC_RESULT2`, then covers DIO DIG/DP/audio/packet/AUX/I2C/misc blocks, DCIO and UNIPHY blocks, panel power sequencing, and DSC blocks. It ends inside the beginning of `dce_dc_dsc2_dispdec_dscc_dispdec` at `regDSCC2_DSCC_PPS_CONFIG4`, so both boundaries cut through macro/address-block continuity.

Within the requested lines there are 2,382 `#define` lines: 1,191 register-offset macros and 1,191 `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `2`.

## APIs And Data Defined

- The tail of `regDP2_*` defines DisplayPort secondary-data, audio M/N readback, MSE/MST allocation, MSA timing, MSO, DSC, ALPM, GSP, stream/link symbol count, and related DP2 register offsets.
- `regDIG2_*`, `regDIG3_*`, and `regDIG4_*` define DIG front-end/back-end, output CRC, test pattern, FIFO, HDMI packet/control/status, ACR, AFMT link, TMDS, DIG version, and forced-disable offsets for DIG instances 2-4.
- `regDP3_*` and `regDP4_*` define complete DP link-encoder register families for link/video control, VID timing and M/N, DPHY training/scrambling/CRC/PRBS/8b10b, secondary packets, MSE/SAT/MST, MSA/MSO/DSC, ALPM, GSP, AUX-less ALPM, and stream/link symbol counters.
- `regAFMT0_*` through `regAFMT4_*` define audio formatter offsets for ACP/VBI/audio packet controls, audio info, IEC 60958 channel status, audio CRC, ramp control, status, infoframe control, interrupt status, audio source control, and AFMT memory power.
- `regDME0_*` through `regDME4_*` and `regVPG0_*` through `regVPG4_*` define DME control/memory control and video packet generator generic packet, GSP, ISRC, MPEG, status, and memory-power offsets.
- `regDP_AUX0_*` through `regDP_AUX4_*` define AUX-channel offsets for AUX control, software control/status/data, arbitration, interrupts, line-status data, DPHY TX/RX controls and status, GTC sync, and PHY wake control.
- DIO support blocks define DPIA mux controls (`regDIO_DPIA_MUX0_*` through `regDIO_DPIA_MUX3_*`), DOUT I2C/DDC controls (`regDC_I2C_*`), DIO scratch/status/memory-power/clock/power/link controls (`regDIO_*`), DIG stream mapper controls for DIG0-4, and `regDC_PERFMON18_*`.
- DCIO blocks define generic DC/DCIO controls, UNIPHY A-E link/channel crossbar offsets, pin straps, pattern generation, soft reset, GPIO/DDC/HPD/GENLK pad controls, AUX pad controls, `regAUXI2C_PAD_ALL_PWR_OK`, and large reserved register ranges for `regDCIO_UNIPHY1_*` through `regDCIO_UNIPHY4_*`.
- `regPWRSEQ0_*` and `regPWRSEQ1_*` define panel power sequencing, GPIO power-sequence, backlight PWM, reference divider, register lock, and spare offsets.
- DSC-related blocks define complete DSCC0 and DSCC1 register sets, DSCCIF0/1 configs, DSC_TOP0/1 controls, DSC perfmon instances 19/20, and the start of DSCC2 through `DSCC_PPS_CONFIG4`.

These macros are the compile-time register-address API exposed by this header. AMD display code uses them with sibling mask/shift definitions and register access helpers to issue MMIO reads, writes, polls, and register-list initializers.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time control flow is limited to the file-level include guard outside the requested range.

Downstream control flow is indirect: display driver code includes this header, expands a `reg...` name into a numeric register offset, pairs it with the corresponding `reg..._BASE_IDX`, and passes both to AMD DC register access macros or table initializers. All sequencing, polling, error handling, and hardware side effects live in consumers outside this header.

## State And Data Effects

The chunk has no local state and performs no reads or writes. Its constants affect hardware state only when consumers use them:

- DP/DIG/DIO writes can configure link timing, link training, HDMI/TMDS formatting, DSC-on-DP control, secondary data packets, audio timing, MST/MSE allocation, ALPM, GSP, and symbol counting.
- AUX/I2C/GPIO/HPD writes and reads affect DDC/EDID traffic, AUX transactions, hotplug/pad state, and PHY wake behavior.
- DCIO/UNIPHY writes can affect clocking, muxing, pad controls, soft reset, pattern generation, and PHY macro reserved controls.
- PWRSEQ writes affect panel power and backlight sequencing.
- DSC writes program PPS/configuration and memory power; DSC reads expose status, interrupt, error, rate-buffer fullness, and debug/perfmon values.

The primary invariant is one register-offset macro paired with one adjacent `_BASE_IDX` macro. In this slice all visible base-index selectors are `2`, so consumers expect the same register aperture class throughout this chunk.

## Dependencies

- The file-level include guard and earlier portions of the generated offset header are outside this chunk.
- Field-level access depends on sibling mask/shift definitions, normally from `dcn_3_6_0_sh_mask.h`, and AMD display helper macros such as register read/write/update field wrappers.
- The repeated instance naming scheme is a dependency for table-style consumers: DP2-4, DIG2-4, AFMT0-4, DME0-4, VPG0-4, AUX0-4, PWRSEQ0-1, DSCC/DSCCIF/DSC_TOP0-2, DC_PERFMON18-20, and DCIO_UNIPHY1-4 must stay aligned with hardware instance numbering.
- Register meanings, valid bit fields, reset values, timing constraints, and side effects are not described in this offset header. They come from hardware register specifications, mask/shift headers, and the display driver code that uses these names.
- Because this is generated hardware data, address provenance depends on the generator or register database outside the requested range.

## Risks And Invariants

- Boundary risk: line 10259 is only `regDP2_DP_DPHY_CRC_RESULT2_BASE_IDX`; the paired address macro is immediately before the requested chunk. Line 12839 is `regDSCC2_DSCC_PPS_CONFIG4`; its `_BASE_IDX` companion is after the requested chunk.
- Macro-pair correctness is critical. A wrong offset or mismatched `_BASE_IDX` can silently direct a register access to the wrong hardware register or aperture.
- Repeated instance families rely on consistent suffixes and strides. A missing or reordered macro can break register-list construction even if the header still preprocesses.
- All visible base indexes are `2`. Introducing a different base index or normalizing this chunk with blocks from another aperture would be a hardware access bug unless the ASIC register map changed accordingly.
- Reserved and spare macros, especially the large `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` ranges and `*_SPARE` registers, should not be treated as safe scratch space without ASIC-specific documentation.
- AUX/I2C/GPIO/PWRSEQ errors can surface as boot display failures, missing EDID, broken hotplug detection, or panel/backlight sequencing issues rather than compile-time failures.
- DSC register mistakes can cause mode-set failures, compression corruption, link instability, or bad error reporting.
- Manual edits to this generated header are high risk unless checked against the source register database and corresponding mask/shift header.

## Unresolved Cross-Chunk References

- The beginning of the DP2 block, including `regDP2_DP_DPHY_CRC_RESULT2`, is before this chunk.
- The remainder of the DSCC2 block, starting with the `_BASE_IDX` for `regDSCC2_DSCC_PPS_CONFIG4` and continuing through later PPS/error/rate/debug registers, is after this chunk.
- Field masks and shifts for every visible register are outside this offset chunk, primarily in the corresponding DCN 3.6.0 mask/shift header.
- All register-access call sites, register-list macros, instance tables, and sequencing logic live in AMD DC/DIO/DCIO/DSC/PWRSEQ driver sources outside this header.
- Hardware-specific reset values, side effects, reserved-register rules, and address-generation provenance require documentation or generator inputs not visible in the requested lines.
