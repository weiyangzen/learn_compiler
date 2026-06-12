# Chunk Research: chunk_e57e656e4f3c_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 51914-54355

## Scope

This chunk is a generated-style AMD DCN 3.6.0 register shift/mask header section. It contains 2,113 `#define` entries for hardware register bit fields, almost entirely paired `__SHIFT` and `_MASK` constants. There are no C functions, structs, enums, conditionals, or executable statements in this line range.

The API surface is the preprocessor namespace consumed by AMD display register-access helpers. Callers name registers and fields through token-concatenating helpers, and those helpers resolve to symbols of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

The chunk starts inside the `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11` group and ends inside the `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` group, so both boundaries require adjacent chunks for complete field coverage.

## APIs and Macro Surface

- `DP_SYM32_ENC2` definitions at lines 51914-52115 cover the tail of HPO DP symbol32 stream encoder 2. The visible fields include `SDP_GSP_CONTROL11-14`, SDP stream control, audio SDP control, metadata packet control, video MSA/VBID/stream/panel replay controls, video CRC control/results/status, symbol count control/status, memory power control, spare, and CRC result registers 2/3.
- `DP_STREAM_ENC3` at lines 52117-52170 defines stream encoder 3 clock gating/status, input mux, audio enable/source, clock-ramp FIFO status/control thresholds, FIFO overflow/status/clear fields, and a full-width spare register.
- `APG3` at lines 52172-52242 defines audio packet generator 3 controls: audio enable/channel count, compressed audio stream handling, debug packet generation, packet enable, audio CRC control/result/status fields, memory power state, and spare bits.
- `DME9` at lines 52244-52273 defines Display Micro Engine control/status fields and memory control fields, including soft reset/ready flags, clock enable/on indicators, halt/status bits, and memory low-power controls.
- `VPG9` at lines 52275-52454 defines video packet generator 9 generic packet access/data, GSP frame and immediate update control bitmaps, generic status, memory power, ISRC access/data, and MPEG info payload fields.
- `DP_SYM32_ENC3` at lines 52456-52977 mirrors a complete HPO DP symbol32 stream encoder instance. It includes control, FIFO, double-buffer, pixel format, MSA registers 0-8, hblank, GSP controls 0-14, SDP/audio/metadata controls, video timing/stream/panel replay controls, CRC control/results/status, symbol counting, memory power, spare, and additional CRC result registers.
- `DP_LINK_ENC0` and `DP_LINK_ENC1` at lines 52979-52988 and 53268-53277 define link encoder clock enable/status and full-width spare fields for two link encoder instances.
- `DP_DPHY_SYM320` and `DP_DPHY_SYM321` at lines 52990-53266 and 53279-53555 define two repeated DP DPHY symbol32 blocks. Each covers link/stream enable, lane enable count, encoder mode, status, SAT update and VC rate/count/status registers, training pattern configuration, PRBS/custom pattern registers, error status, symbol override, symbol count status/control, CRC config/status/count, and related interrupt or clear fields.
- `DCHVM` at lines 53557-53596 defines host-VM control, clock, memory, RIOMMU control, and RIOMMU status fields.
- `DLPC` at lines 53598-53641 defines display low-power controller enable/mode, current count, OPTC snapshot selection, power-up/resync controls, ZSC low-noise power-up, spare, and counter-init fields.
- `DPIA_MU` and DPIA glue/perf fields at lines 53643-53980 define global and per-port DPIA clock/reset controls, per-port TPI credit/status reporting, max credit count, interrupt status/control/ack, RBBMIF timeout and invalid-access diagnostics, microsecond reference controls, port adapter status, IO enable, debug control, six performance counter controls, perf counter index/data, and spare fields.
- `AZALIA_F2` codec endpoint fields at lines 53984-54355 define converter format/channel/digital controls, audio widget capability and stream-format parameters, pin response/configuration/status controls, speaker/channel allocation, downmix and ACP data windows, audio descriptors, multichannel enable/mute/channel IDs, lip-sync, HBR, sink info, IEC 60958 channel-status override fields, LPIB snapshot/data/timer, format change reporting, wireless display identification, remote keepalive, and the beginning of pin audio-widget capability masks.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. The data flow is compile-time and indirect:

1. Display driver code selects a register and field through AMD register helper macros.
2. Those helpers concatenate tokens to form this header's `__SHIFT` and `_MASK` macro names.
3. The shift/mask pair is used to encode writes into, or decode reads from, memory-mapped hardware registers.

Most fields appear in strict pairs: one `__SHIFT` macro and one `_MASK` macro. Repeated hardware instances use numeric suffixes in the register prefix, such as `DP_SYM32_ENC2/3`, `DP_DPHY_SYM320/321`, `DP_LINK_ENC0/1`, `DPIA_PORT0-3`, and `DPIA_PERF_COUNT_CONTROL0-5`. This repetition is part of the API contract because downstream helper macros depend on exact token spelling.

## State Represented

The represented state is hardware register state, not local software state:

- DP stream and symbol32 encoder state covers clocking, stream muxing, audio enable/source, SDP/GSP packet scheduling, video stream enable/status, MSA/VBID timing, metadata packet timing, CRC generation/readback, symbol counters, and memory power state.
- APG/VPG/DME state covers audio/video packet generation, generic packet staging, CRC diagnostics, packet-update timing, memory low-power controls, DME readiness, and DME halt/status bits.
- DPHY state covers lane/link/stream enables, encoder mode, VC rate accounting, SAT status, training pattern and PRBS/custom symbol generation, error status, symbol override/counting, and CRC measurement.
- DCHVM/DLPC state covers display host-VM and low-power controller controls, clock/memory policy, RIOMMU diagnostics, power-up sequencing, and counter/snapshot controls.
- DPIA state covers per-port clock/reset readiness, TPI credit flow, interrupt/status/ack bits, RBBMIF timeout/invalid access reporting, microsecond reference setup, port adapter status, IO enable, and performance counter controls/results.
- AZALIA codec endpoint state covers converter stream format, channel stream IDs, digital converter flags, audio widget capabilities, pin response/configuration fields, HDMI/DP speaker/channel allocation, audio descriptor data, multichannel routing/mute, channel-status overrides, LPIB snapshots, coding type, format-change status, and keepalive capability.

## Dependencies

This `_sh_mask` header section depends on matching DCN 3.6.0 register address definitions and generated register lists elsewhere in the AMD display stack. The constants are useful only when paired with MMIO address macros and register access helpers that know how to map each block instance to the correct hardware address.

The chunk also depends on the naming convention used throughout AMD DC register code: register helpers assume exact macro suffixes for shifts and masks. A consumer may compile successfully against these definitions while still programming hardware incorrectly if a mask or shift is numerically wrong.

## Risks

- Boundary incompleteness: the first two shift fields for `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11` are outside this chunk, while the final `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` mask set continues after this chunk.
- Generated macro drift: these constants must match the silicon register specification and companion address header. Manual edits are high risk because the C compiler cannot validate hardware bit semantics.
- Pairing assumptions: register helpers generally require both a `__SHIFT` and `_MASK` symbol for a field. Missing, misspelled, or split boundary pairs can break token concatenation or lead to incorrect register programming.
- Repeated-instance consistency: `DP_SYM32_ENC2/3`, `DP_DPHY_SYM320/321`, `DPIA_PORT0-3`, and `DPIA_PERF_COUNT_CONTROL0-5` are highly repetitive. A generation error in only one instance could produce pipe-specific or port-specific display failures.
- Status/clear semantics: many fields are status, pending, acknowledge, reset-done, overflow-clear, or invalid-access-clear bits. Treating these as ordinary configuration bits may lose events, clear diagnostics, or miss synchronization with frame boundaries.
- Wide and high-bit masks: fields such as full-width data/result masks (`0xFFFFFFFFL`) and bit 31 masks (`0x80000000L`) require callers to avoid signed-width assumptions when shifting, comparing, or storing values.

## Unresolved Cross-Chunk References

- `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11` begins before line 51914. The `GSP_VIDEO_CONTINUOUS_TRANSMISSION_ENABLE` and `GSP_IDLE_CONTINUOUS_TRANSMISSION_ENABLE` shift fields are in the previous chunk.
- Earlier `DP_SYM32_ENC2` register groups, including the start of the encoder 2 block and GSP controls 0-10, are outside this chunk.
- `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` continues after line 54355. Its remaining masks, including output amplifier, amplifier override, stripe, processing widget, unsolicited response, connection list, digital, power, LR swap, delay, and type masks, are in the next chunk.
- Later `AZALIA_F2_CODEC_PIN_PARAMETER_*` groups continue beyond this chunk and are needed for complete pin capability reporting.
- Address definitions for every register named here are outside this `_sh_mask` line range and must be resolved from companion DCN 3.6.0 ASIC register headers.
