## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Partial chunk of a generated AMD DCN 4.1.0 ASIC register shift/mask header. This portion defines C preprocessor constants for Azalia/HD-audio related register fields: each symbol maps a hardware register field to a bit shift and mask value.

Purpose:
- Provides `_SHIFT` and `_MASK` constants used by AMDGPU/DCN code to pack, unpack, read, and write MMIO register fields.
- The visible scope is almost entirely audio/HDMI/DisplayPort audio plumbing: Azalia codec sink info, CRC results, input converter/pin controls, root/function parameters, stream latency counters, and endpoint codec/pin controls.

Important symbol groups:
- `AUDIO_DESCRIPTOR9` through `AUDIO_DESCRIPTOR13`: max channels, supported frequencies, descriptor byte 2, stereo frequency support.
- `AZALIA_F2_CODEC_PIN_CONTROL_*`: manufacturer/product IDs, sink description length, port IDs, sink description bytes, input converter/pin controls, unsolicited responses, pin sense, multichannel enable, HBR, LPIB snapshots, infoframes, channel status, widget and pin capabilities.
- `AZALIA_INPUT_CRC{0,1}_CHANNEL*` and `AZALIA_CRC{0,1}_CHANNEL*`: full-width 32-bit CRC result fields for channels 0-7.
- `AZALIA_F2_CODEC_ROOT_*` and `AZALIA_F2_CODEC_FUNCTION_*`: codec root/function parameters, power state, subsystem ID, reset, stream formats, supported rates, power-state capability bits.
- `AZF0STREAM0` through `AZF0STREAM15`: repeated stream latency/FIFO counters, including min/max FIFO size, max latency support, counter reset, worst-case latency, cumulative latency, and request count.
- `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, and start of `AZF0ENDPOINT2`: repeated endpoint audio codec converter and pin-control fields, including format, stream/channel ID, digital converter status bits, supported size/rates, speaker/channel allocation, ACP data, audio descriptors 0-13, multichannel enables, lipsync, HBR, sink info, hot-plug/audio enable, unsolicited response forcing, IEC 60958 channel-status override fields, interrupts, and format-change state.

Dependencies and integration:
- This header has no functions, types, or runtime logic in the visible chunk; it is consumed by driver code and register helper macros elsewhere.
- Naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, making it suitable for generic AMD register access helpers that combine mask/shift constants.
- The constants are ABI/hardware-contract relevant: changing values changes how driver code interprets DCN hardware registers.

Risks:
- High risk from manual edits: most definitions are generated and repetitive; a one-bit mask or shift error can silently corrupt hardware programming.
- Many endpoint and stream blocks are structurally duplicated. Copy/paste or generator bugs may affect multiple instances.
- Some fields use full-width masks like `0xFFFFFFFFL`; consumers must avoid shifting into signed/overflow-prone intermediate types.
- The chunk ends mid-definition at `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED__FORMAT_CHANGED_MASK 0x0`, so this visible value may be incomplete due to chunk truncation and should not be treated as the complete file’s final definition.

Study notes:
- Treat this as hardware register metadata, not business logic.
- Read it alongside the corresponding register address header and consuming AMDGPU register helper macros to understand actual MMIO access.
- For endpoint behavior, compare `AZF0ENDPOINT0/1/2` blocks mechanically; visible fields are mostly identical apart from endpoint index.
- For audio-format work, the key fields are converter format, stream/channel ID, digital converter bits, supported rates, audio descriptors, channel allocation, HBR, LPIB, and format-change interrupt/status fields.
