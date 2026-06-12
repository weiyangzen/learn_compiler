# Chunk Research: chunk_40fe6af70fd7_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 37807-40214

## Scope

This chunk is a generated AMD DCN 4.2 register shift/mask header slice. It contains no executable functions, structs, enums, or inline helpers. Its API surface is the set of `#define` constants naming register bitfield shifts and masks. Driver code uses these constants with register access helpers to pack, update, and decode hardware register fields.

The chunk starts in the middle of `DC_I2C_DDC2_SPEED`: only `DC_I2C_DDC2_SPEED__DC_I2C_DDC2_PRESCALE_MASK` is inside this chunk, while the related shifts and other masks are above the requested range. It ends after the complete `DP0_DP_AUXLESS_ALPM_CNTL2` field definitions; the next chunk continues with `DP0_DP_AUXLESS_ALPM_CNTL3`.

## Register Blocks Covered

- DC I2C/DDC control:
  - Completes part of DDC2 speed, then defines DDC2-DDC5 setup fields for data/clock drive, EDID detect, enable, delays, and time limits.
  - Defines DDC3-DDC5 speed fields for threshold, stall filtering, start/stop timing, and prescale.
  - Defines `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3` transaction descriptors: read/write direction, stop-on-NACK, start/stop control, and byte count.
  - Defines indexed I2C data access and EDID detect control.
  - Defines `DC_I2C_READ_REQUEST_INTERRUPT` bits for DDC1-DDC6 and DDCVGA request occurred/int/ack/mask plus global ack-enable and interrupt-type controls.

- DIO misc:
  - Defines scratch registers `DIO_SCRATCH0` through `DIO_SCRATCH7`.
  - Defines DP ALPM wakeup interrupt status bits per DIGA-DIGG.
  - Defines memory power state/control fields for I2C and DPA-DPG memories, including light-sleep disable/force state.
  - Defines DIO clock gating controls for display, reference, SOC, symbol, front-end, DP reference, and HDCP-related clocks.
  - Defines power-management reset/busy fields, HDMI RX status timer fields, PSP interrupt status/clear fields, and DIO enable status.

- DIG stream mapper:
  - Defines `DIG0_STREAM_MAPPER_CONTROL` through `DIG4_STREAM_MAPPER_CONTROL`, each exposing a `DIG_STREAM_LINK_MAPPER` bitfield. These map DIG streams to link instances.

- DC perfmon instance 16:
  - Defines performance counter control, state, perfmon control, current-value interrupt/miscellaneous fields, and low/high counter value fields.
  - Important state fields include counter enable/reset/clear, test debug index/data, counter mode, event select, windowing, overflow, accumulated value, and interrupt clear/status/mask.

- VPG0 generic/secondary data packet controls:
  - Defines generic packet data indexing and byte lanes.
  - Defines frame-update and immediate-update controls for VPG generic packets 0-14, with matching pending bits.
  - Defines generic lock/conflict status and clear, VPG memory power controls, and ISRC1/2 indexed data access.

- APG0 audio packet generator:
  - Defines reset and enable controls, DP audio stream ID, ASP channel count override, debug generator controls, packet source selection, ACP and audio info debug fields.
  - Defines IEC 60958 channel-status fields, audio CRC control/result fields, ramp debug controls, status/overflow/clear fields, debug audio DTO fields, memory power controls, and spare register.

- DME0 metadata engine:
  - Defines metadata hubp requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable fields, missed-transmission status/clear, and memory power controls.

- DIG0 display encoder front-end/back-end, HDMI, and TMDS:
  - Defines FE source/stereosync/bypass, FE clock mode/enable/reset/gated-clock statuses, FE enable, output CRC, test/random pattern, and FIFO controls/status.
  - Defines HDMI metadata, core HDMI control/status, audio packet delay, ACR send/select/source/auto-send/N-multiple, VBI packet sends, infoframe and generic packet controls 0-10, Dolby Vision related fields, DB pending/taken/lock/disable, ACR CTS/N programmed and readback values, and FE audio source/APG clock enable.
  - Defines BE clock mode/enable/reset/HDCP reset, BE source selection, dual-link/swap/RB switch/HPD select, BE enable, TMDS sync/control character/pattern/DC balance/control-bit generation fields, and DIG version type.

- DP0 DisplayPort link/stream block:
  - Defines link training and status, pixel format, MSA colorimetry/misc/timing/VBID, lane configuration, video stream enable/status/defer/keepout, steer FIFO, DPHY controls, training pattern selection, symbols, 8b/10b, PRBS, scrambler, CRC controls/results/status, TU control, pixel-format double-buffering, secondary-data packet control, audio N/M/readbacks, timestamp, packet control, MSE rate/SAT/update/status/link timing/misc, HBR2 pattern, hblank, MSO controls, SEC controls 2-7, DP double-buffer control/status, metadata transmission, ALPM control, GSP8-GSP11 controls, GSP enable double-buffer status, and AUX-less ALPM controls 1-2.

## API Surface

Every macro follows the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned 32-bit bit mask.

Consumers are expected to combine a field value with `SHIFT` and `MASK`, usually through AMD register helper macros rather than by open-coded arithmetic. The constants are effectively ABI-like for the DCN 4.2 hardware register layout: renaming or changing a value would break callers that program or decode those fields.

## Control Flow and State

There is no C control flow in this chunk. The hardware state represented by the fields includes:

- I2C/DDC transaction state and interrupts.
- DIO memory/clock/power-management state.
- Performance counter enable, window, overflow, and interrupt state.
- Generic packet update and pending state for VPG/DP/HDMI packets.
- Audio packet generator enable, debug, CRC, FIFO overflow, and DTO state.
- DIG front-end/back-end enable/reset/FIFO/CRC/test-pattern state.
- HDMI packet scheduling, audio clock regeneration, metadata, Dolby Vision, and double-buffer state.
- DisplayPort stream/link state, DPHY/FEC/scrambler/CRC state, MST/MSE slot allocation state, secondary packet scheduling, MSO, GSP, and ALPM/AUX-less ALPM state.

Several fields are write-to-command or write-to-clear style by naming convention, such as `*_ACK`, `*_CLEAR`, `*_CLR`, `*_RESET`, `*_SEND`, `*_DB_TAKEN_CLR`, and `*_TRANSMISSION_MISSED_CLR`. Several fields are status/pending/readback style, such as `*_STATUS`, `*_PENDING`, `*_TAKEN`, `*_DONE`, `*_ACTIVE`, `*_MISSED`, and `*_READBACK`. Correct call-site behavior depends on the hardware register semantics outside this header.

## Dependencies

- This header depends on the generated DCN 4.2 register map and must match companion address headers for the same ASIC generation. The macros only define field positions; register addresses are elsewhere.
- The naming is coupled to AMD display core register helper conventions that construct register field lists from `REG__FIELD` names.
- Many blocks are channelized or instanced by name: DDC1-DDC6/DDCVGA, DIG0-DIG4, DIGA-DIGG, APG0, VPG0, DME0, and DP0. Cross-instance code likely expects matching definitions for other DIG/DP/APG/VPG instances in other ranges of this oversized file.
- Fields such as HDMI, DP, MSA, MSE, MSO, GSP, ALPM, FEC, HDCP, Dolby Vision, IEC 60958, ACP, and ISRC are tied to display protocol specifications, but this header does not encode semantic validation rules.

## Risks

- Because the file is generated register metadata, hand editing any shift or mask risks silent hardware programming failures.
- The chunk boundary splits `DC_I2C_DDC2_SPEED`; a reader using only this report would miss the DDC2 threshold/filter/start-stop shift/mask definitions and the DDC2 prescale shift from the preceding chunk.
- Bitfield names with suffixes like `_MASK_MASK` are generated from fields that themselves end in `_MASK`; tooling must not collapse or deduplicate these names.
- Some mask widths are broad, including full 32-bit fields and high-bit fields such as `0x80000000L`; consumers must preserve unsigned/register-width behavior when manipulating them.
- Write-one-to-clear or command-like fields cannot be safely inferred from masks alone. For example, clear/ack/send/reset fields require hardware-sequence knowledge from call sites or register documentation.
- Many repeated packet controls have numbered generic/GSP fields. Off-by-one mistakes in generated tables or manual mapping would affect packet scheduling and double-buffering.
- Several status/control fields share registers, so read-modify-write callers must mask carefully to avoid clearing sticky status or asserting command bits unintentionally.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DC_I2C_DDC2_SPEED`, including the comment header and most field definitions.
- Earlier chunks likely define DDC1 speed/setup/status fields and possibly DDC6/DDCVGA setup/status fields that are referenced by the shared read-request interrupt register in this chunk.
- Later chunks continue the DP0 AUX-less ALPM register family with `DP0_DP_AUXLESS_ALPM_CNTL3` and following DP0 symbol-count/status registers.
- Address definitions for all registers named here are outside this `*_sh_mask.h` chunk and must be correlated with companion generated address headers.
- Equivalent definitions for other instances, such as DP1+, DIG5+, APG1+, VPG1+, or DME1+, are not visible in this chunk and must be checked elsewhere before generalizing instance behavior.
