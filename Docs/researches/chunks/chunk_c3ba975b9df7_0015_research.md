# Chunk Research: chunk_c3ba975b9df7_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 34769-37167

## Scope Notes

This chunk is a generated DCN 2.1 register shift/mask header slice for display I/O AUX, DIG, and DP blocks. It contains only C preprocessor constants: no functions, structs, enums, executable statements, or data allocation.

The requested range begins inside the `DP_AUX3_AUX_SW_STATUS` mask group, continues through the remaining `DP_AUX3` low-speed/GTC/PHY wake fields, covers the complete `dce_dc_dio_dp_aux4_dispdec` address block, covers the complete `dce_dc_dio_dig0_dispdec` and `dce_dc_dio_dp0_dispdec` address blocks, starts the `dce_dc_dio_dig1_dispdec` address block, and ends at the first shift define for `DIG1_AFMT_ISRC2_0`. Within the range there are 2170 `#define` lines: 1078 shift macros and 1092 mask macros. The imbalance is expected because the chunk starts in a run of masks and ends in a run of shifts.

## APIs And Register Field Constants

The exported API surface is the generated macro namespace for DCN 2.1 bit positions and masks. Consumers combine these names with register-address macros from `dcn_2_1_0_offset.h` and AMDGPU/DC register access helpers.

Major visible macro groups:

- `DP_AUX3` tail:
  - The chunk starts with the remaining `DP_AUX3_AUX_SW_STATUS` masks for software AUX receive timeout, overflow, HPD disconnect, invalid framing/sync/start/stop, reply byte count, and arbiter status.
  - `DP_AUX3_AUX_LS_STATUS`, `AUX_SW_DATA`, and `AUX_LS_DATA` define low-speed AUX status and byte/index access fields.
  - `DP_AUX3_AUX_DPHY_*` defines AUX DPHY transmit reference/rate/divider, precharge and output-enable timing, receive windows, timeout lengths, TX/RX state, and measured half-symbol periods.
  - `DP_AUX3_AUX_GTC_SYNC_*` defines GTC sync enable, calibration intervals, lock acquisition/maintenance periods, error thresholds, controller status/acks, sync transaction status, and wake request bits in `AUX_PHY_WAKE_CNTL`.
- Full `DP_AUX4` block under `dce_dc_dio_dp_aux4_dispdec`:
  - Repeats the AUX controller model for instance 4: `AUX_CONTROL`, software/arbiter/interrupt controls, software and low-speed status, software and low-speed data, DPHY TX/RX control and status, GTC sync controls/status, and PHY wake controls.
  - Field families include AUX enable/reset, low-speed enable/clear, software transaction enable/go/start delay/filter lengths, arbitration masks, interrupt masks and acks, receive error classification, reply byte count, and GTC master/sync state.
- Complete `DIG0` block under `dce_dc_dio_dig0_dispdec`:
  - Frontend and test controls: `DIG0_DIG_FE_CNTL`, output CRC controls/result, clock/test/random pattern registers, FIFO status/calibration fields, lane enables, version, audio clock controls, and force-disable.
  - HDMI controls: metadata packet scheduling, generic packet line controls, HDMI main control/status, audio packet controls, ACR controls and values, VBI packet controls, audio/MPEG infoframe controls, generic packet send/continuous/line-reference controls, generic immediate-send controls, general-control AVMUTE fields, and double-buffer controls.
  - AFMT/audio formatter controls: ISRC packet byte storage, MPEG info bytes, generic packet header/body byte registers, HDMI ACR readback/status, audio info bytes, IEC 60958 channel-status bytes, audio CRC/ramp/status, AFMT packet/VBI/infoframe controls, audio source select, and generic packet frame/immediate update pending bits.
  - TMDS/backend controls: backend enable controls, TMDS control characters, sync patterns, control-bit generators, DC balancer, and per-control-lane data selection/delay/invert/modulation/feedback/pattern fields.
- Complete `DP0` block under `dce_dc_dio_dp0_dispdec`:
  - Link and stream setup: link training complete/status, embedded panel mode, pixel encoding/depth/combine, MSA colorimetry and misc bytes, UDI lane count, stream enable/defer/status/keepout, video M/N generation, video N/M values, link framing, HBR2 eye pattern, VBID/MSA placement, stream-disable interrupt controls, and FIFO/TU overflow flags.
  - DPHY/link training and validation: FEC enable/ready/active status, bypass/skew bypass, training-pattern select, symbol pattern registers, 8b/10b state, PRBS, scrambler controls, CRC enable/control/result/MST status, fast training controls/status, bit-swap controls, and HBR2 pattern controls.
  - Secondary data/audio and MST/MSO/DSC: DP secondary packet control groups, audio N/M and readbacks, timestamp, packet counters, MSE rate and SAT source/slot allocation/update/status, link timing, misc controls, MSO stream enables, DSC mode/slice width, metadata transmission, DSC bytes per pixel, and ALPM PHY sleep/standby controls.
  - `DP0_DP_DB_CNTL` and `DP0_DP_MSA_VBID_MISC` expose double-buffer and VBID/MSA override state.
- `DIG1` start under `dce_dc_dio_dig1_dispdec`:
  - The chunk covers the same early DIG/HDMI/AFMT model as DIG0 through `DIG1_AFMT_ISRC1_4`.
  - It ends immediately after `DIG1_AFMT_ISRC2_0__AFMT_UPC_EAN_ISRC16__SHIFT`, so the rest of that register and later DIG1 groups belong to the next chunk.

All macros follow the generated convention `REGISTER__FIELD__SHIFT` for a bit offset and `REGISTER__FIELD_MASK` for the already-positioned field mask. Common shapes include single-bit command/status flags, byte-packed packet payload fields at shifts `0x0`, `0x8`, `0x10`, and `0x18`, 16-bit line/timing halves, 24-bit video/audio counter values, and 2- to 4-bit selectors.

## Control Flow

There is no runtime control flow in this chunk. The header contributes constants during preprocessing and compilation.

The implied external control flow is:

1. Select a memory-mapped register address macro from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`, such as `mmDP_AUX4_AUX_CONTROL`, `mmDIG0_DIG_FE_CNTL`, `mmDP0_DP_LINK_CNTL`, or `mmDIG1_AFMT_ISRC2_0`.
2. Use AMDGPU/DC register helpers to read, write, poll, or read-modify-write the corresponding 32-bit hardware register.
3. Use this chunk's `*_MASK` and `*__SHIFT` constants to isolate status fields or encode new command/configuration fields.
4. Rely on driver-side sequencing for resets, packet scheduling, AUX transactions, link training, stream enable/disable, double-buffer update, and interrupt acknowledgment.

The chunk itself does not enforce any ordering, locking, timeout, or legal-value constraints. Those semantics are in the display driver code and hardware specifications.

## State And Data Model

The state represented here is hardware register state, not C memory state. Including the header creates no objects and mutates no software state.

Important data-shape patterns visible in this range:

- AUX instances model active software transactions and low-speed/GTC sync transactions with done/request bits, receive timeout/error classifications, reply byte counts, interrupt masks/acks, DPHY timing controls, measured TX/RX status, GTC lock/error state, and PHY wake handshakes.
- HDMI and AFMT packet data is byte-packed into 32-bit registers. ISRC, MPEG info, generic packet header/body, audio info, ACR, and IEC 60958 fields all use repeated byte or halfword packing patterns.
- HDMI/AFMT packet controls distinguish one-shot send bits, continuous-send bits, frame-update requests, immediate-update requests, pending mirrors, line-reference mode, line numbers, and packet missed/error status.
- DIG frontend/backend state includes source selection, start/enable, stereo sync selection/gating, Dolby Vision enable/metadata-missed state, symbol clock state, FIFO calibration and error status, lane enable bits, and force-disable.
- DP link state covers stream enable/status, link training complete/status, lane count, MSA and VBID fields, M/N timing, DPHY FEC/CRC/training/scrambler/PRBS controls, and fast-training status.
- DP MST/MSO state is represented through MSE rate/update registers, SAT stream source and slot allocation fields, status mirrors, MSO stream ID and packet enables, and secondary packet send/active/pending state.
- DP DSC and metadata state appears in `DP0_DP_DSC_CNTL`, `DP0_DP_DSC_BYTES_PER_PIXEL`, and `DP0_DP_SEC_METADATA_TRANSMISSION`.
- ALPM state appears in `DP0_DP_ALPM_CNTL` through PHY sleep/standby send, pending, immediate, line-number, and link-training-switch fields.

Because masks are already shifted into register position, the associated `__SHIFT` values are for encoding/decoding field payloads. The mask constants themselves are not raw field-width masks.

## Dependencies

This chunk depends structurally on the rest of `dcn_2_1_0_sh_mask.h` for the file-level include guard, earlier generated definitions, and adjacent register groups split by the requested line range.

The direct register-address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`. Sample paired offsets observed there include:

- `mmDP_AUX3_AUX_SW_STATUS` at `0x1fa8`, base index `2`.
- `mmDP_AUX4_AUX_CONTROL` at `0x1fc0`, base index `2`.
- `mmDIG0_DIG_FE_CNTL` at `0x2068`, base index `2`.
- `mmDP0_DP_LINK_CNTL` at `0x2108`, base index `2`.
- `mmDIG1_DIG_FE_CNTL` at `0x2168`, base index `2`.
- `mmDIG1_AFMT_ISRC2_0` at `0x2182`, base index `2`.

Repository include sites for this generated DCN 2.1 header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.c`

Equivalent field families also appear in other generated ASIC headers for nearby display generations. The strong repetition across AUX, DIG, and DP instances indicates this is hardware-description data consumed by common display driver register macros, not hand-authored behavior.

## Risks And Edge Cases

- The chunk starts inside `DP_AUX3_AUX_SW_STATUS`. The comment header, all shifts, and the first masks for `AUX_SW_DONE`, `AUX_SW_REQ`, and `AUX_SW_RX_TIMEOUT_STATE` are before line 34769.
- The chunk ends inside `DIG1_AFMT_ISRC2_0`. Only `AFMT_UPC_EAN_ISRC16__SHIFT` is present; the remaining shifts and all masks for that register are after line 37167.
- `*_MASK` constants are already shifted. Code that shifts these masks again, or treats them as unshifted field-width masks, will program the wrong bits.
- Several fields are status, pending, interrupt, or acknowledge bits rather than ordinary configuration bits. Examples include AUX receive errors, GTC sync acks, HDMI/AFMT pending bits, FIFO/CRC/status bits, DP stream-disable ACKs, MSE/SAT status, and ALPM pending bits. Blind read-modify-write updates can clear or disturb hardware state.
- Packet send/update controls have timing semantics not documented here. HDMI generic packets, AFMT frame/immediate updates, DP secondary data packets, metadata packets, and DSC/PPS-related fields depend on video timing and packet scheduler state.
- AUX DPHY and GTC sync fields expose timing, retry, lock, and error thresholds. Incorrect values can affect AUX transaction reliability and HPD/GTC synchronization.
- DIG0/DIG1 and DP0/AUX3/AUX4 instance prefixes are plain macro names. Instance mixups compile cleanly while targeting the wrong display engine.
- DCN 2.1 adds fields such as Dolby Vision metadata controls, DP FEC/DSC metadata, and ALPM controls in this visible range. Reusing older-generation assumptions against this header can miss required bits or program unsupported layouts.
- Constants use C long literals with an `L` suffix even though the hardware registers are 32-bit fields. Callers should preserve the driver register-helper width model and not infer host `long` semantics.
- The generated file is a hardware contract. Manual deduplication or cleanup across near-identical groups risks silent display, audio, AUX, HDMI, DP, MST/MSO, DSC, or power-management regressions.

## Unresolved Cross-Chunk References

- `DP_AUX3_AUX_SW_STATUS` is incomplete in this chunk. Earlier lines contain its comment marker, shifts, and first masks.
- Earlier `DP_AUX3` control, software control, arbitration control, interrupt control, and the beginning of software status are before line 34769.
- `DIG1_AFMT_ISRC2_0` is incomplete in this chunk. Later lines contain `AFMT_UPC_EAN_ISRC17` through `19`, all masks for bytes 16 through 19, and subsequent `DIG1` HDMI/AFMT/TMDS groups.
- Later `DIG1` and matching `DP1` address blocks are outside this range and are needed to compare instance parity with the complete `DIG0`/`DP0` model.
- The file's include guard, license, and earlier DCN 2.1 register definitions are outside this chunk.
- Register address macros and base indices live in `dcn_2_1_0_offset.h`, not in this shift/mask chunk.
- Actual operational behavior lives in AMDGPU/DC users of these macros: resource construction, IRQ handling, GPIO translation/factory code, DMUB DCN 2.1 code, link training, stream encoder setup, AUX transactions, packet programming, and power-management flows.
