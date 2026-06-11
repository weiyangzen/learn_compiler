## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a partial view of an AMD DCN 3.1.4 ASIC register shift/mask header. It contains only C preprocessor `#define`s for hardware register bit fields, using the naming pattern `BLOCK_REGISTER__FIELD__SHIFT` and `..._MASK`. The chunk starts mid-definition in the `DP3` area and ends mid-`DP4_DP_GSP8_CNTL`, so both file boundaries and some register groups are incomplete.

Important visible register groups:

- `DP3_*`: DisplayPort 3 DPHY, secondary packet, MSE/MST, MSA timing, MSO, DSC, GSP, metadata, DB, ALPM, and AUX-less ALPM controls. Fields cover 8b/10b reset/disparity, PRBS, scrambler, CRC, fast training, secondary data packet enables, audio `M/N`, MST slot allocation, timing params, DSC mode, generic secondary packet sends, double-buffer pending/status, and low-power link sequences.
- `VPG4_*`: Video packet generator generic packet access/data, frame and immediate update controls for generic packets 0-14, status/conflict bits, memory power, ISRC data, and MPEG info fields.
- `AFMT4_*`: Audio formatter controls for VBI/audio packets, HDMI audio layout/channel enable, audio infoframe fields, IEC 60958 channel status words, audio CRC, ramp/test generation, FIFO/status bits, audio source select, and memory power.
- `DME4_*`: Metadata engine enable, stream type, HUBP requestor id, double-buffer pending/taken/disable bits, transmission missed flags, and DME memory power state.
- `DIG4_*`: Digital encoder front/back-end controls, output CRC, test/random patterns, FIFO control, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI DB control, AFMT clock, TMDS control characters/patterns/DC balancer/control generation, version, and force-disable.
- `DP4_*`: DisplayPort 4 link, pixel format, MSA, stream, DPHY, timing, secondary packet, MSE/MST, MSO, DSC, GSP, DB, metadata, and ALPM controls. Many fields mirror the earlier `DP3_*` definitions with the `DP4_` prefix.

Dependencies are implicit rather than expressed: this chunk has no includes, functions, structs, or executable code. Its consumers are C code that includes this header and combines these constants with register read/modify/write helpers. The `L` suffix on masks makes them long integer constants, which matters for type promotion in register expressions.

Integration role: these definitions form the bitfield contract between the AMD DRM display driver and DCN hardware registers. They let higher-level display code program DisplayPort/HDMI link state, secondary packets, audio formatting, metadata transmission, timing, test patterns, power states, and double-buffered updates without hardcoding raw bit positions at call sites.

Risks and study notes:

- Treat values as hardware ABI. A wrong shift or mask can silently program the wrong register bits.
- Many control/status pairs use `*_PENDING`, `*_TAKEN`, `*_ACK`, `*_CLR`, or `*_MASK`; code using them must distinguish writable command/clear bits from read-only status bits.
- Repeated DP3/DP4 layouts suggest per-instance register blocks; copy/paste drift between instances would be easy to miss.
- Several fields span high bits, including `0x80000000L`; signedness assumptions in downstream code should be checked if values are cast or shifted.
- The visible chunk is generated-style data, so manual edits should be avoided unless synchronized with the source register specification.
