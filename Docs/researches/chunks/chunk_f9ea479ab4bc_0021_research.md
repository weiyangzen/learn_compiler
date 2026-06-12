# Chunk Research: chunk_f9ea479ab4bc_0021

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 49444-51920

## Scope

This chunk is a generated AMD DCN 2.1.0 register shift/mask header segment. It contains only C preprocessor constants, not functions, structs, or executable logic. The constants describe bit positions (`__SHIFT`) and bit masks (`__MASK`) for Azalia/HD-audio controller, codec, stream, and endpoint indexed register fields.

The chunk starts inside the `AZALIA_INPUT_CRC0` result group at channel 6 and ends inside `AZF0ENDPOINT3_AZALIA_F0_CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER`, after the `NON_AUDIO_MASK` definition. Both boundaries therefore depend on adjacent chunks for complete register-family coverage.

## APIs and Constants

The exposed API surface is a set of macros consumed by AMDGPU/DCN register access helpers and generated register lists. Each register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`: zero-based bit offset.
- `<REGISTER>__<FIELD>_MASK`: bit mask with an `L` suffix, typically 32-bit wide.

Major macro groups in this chunk:

- CRC result fields:
  - `AZALIA_INPUT_CRC0_CHANNEL6/7__INPUT_CRC_CHANNEL6/7`.
  - `AZALIA_INPUT_CRC1_CHANNEL0..7__INPUT_CRC_CHANNEL0..7`.
  - `AZALIA_CRC0_CHANNEL0..7__CRC_CHANNEL0..7`.
  - `AZALIA_CRC1_CHANNEL0..7__CRC_CHANNEL0..7`.
  - These are full-register 32-bit masks with shift `0x0` and mask `0xFFFFFFFFL`.

- F2 input endpoint codec and pin-control fields under `azinputendpoint_f2codecind`:
  - Converter format fields: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, `STREAM_TYPE`.
  - Converter stream routing: `CHANNEL_ID`, `STREAM_ID`.
  - Digital converter flags: `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, `KEEPALIVE`.
  - Widget and pin capabilities: audio channel capability, amplifier flags, format override, unsolicited response, connection list, digital/power/LR-swap, type, impedance/jack/HDMI/DP capability fields.
  - Pin controls: input enable, unsolicited response tag/enable, pin sense, default configuration fields, channel allocation, HBR, per-channel multichannel enable/mute/channel ID, LPIB snapshot/counter fields, input activity/status/infoframe, channel status.

- F2 root/function codec fields under `azroot_f2codecind`:
  - Vendor/device ID, revision ID, subordinate node count.
  - Power state set/active, clock-stop support, power settings reset.
  - Subsystem ID byte views, converter synchronization, codec reset.
  - Function parameters for group type, supported size/rates, stream formats, and power states.

- Stream indexed fields under `azf0stream0_streamind` through `azf0stream15_streamind`:
  - `AZF0STREAM<N>_AZALIA_FIFO_SIZE_CONTROL`: `MIN_FIFO_SIZE`, `MAX_FIFO_SIZE`, `MAX_LATENCY_SUPPORT`.
  - `AZF0STREAM<N>_AZALIA_LATENCY_COUNTER_CONTROL`: `AZALIA_LATENCY_COUNTER_RESET`.
  - `AZF0STREAM<N>_AZALIA_WORSTCASE_LATENCY_COUNT`, `CUMULATIVE_LATENCY_COUNT`, and `CUMULATIVE_REQUEST_COUNT`: full-width counters.

- Endpoint indexed fields under `azf0endpoint0_endpointind`, `azf0endpoint1_endpointind`, and `azf0endpoint2_endpointind`:
  - Converter capability, stream format, channel/stream ID, digital converter, supported size/rates.
  - Stripe control, ramp rate, GTC presentation-time embedding, and GTC counter delta/min/max.
  - Pin widget/capability, unsolicited response, pin sense, output widget enable, speaker/channel allocation.
  - Audio descriptor `0..13` layouts for supported frequencies and descriptor bytes.
  - Multichannel enable/control fields, lipsync, HBR, sink information `0..8`, hot-plug control, forced unsolicited response, default pin configuration, multichannel mode.
  - IEC 60958 channel-status override registers `CODEC_CS_OVERRIDE_0..8`.
  - Association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed status, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.

- Endpoint 3 begins under `azf0endpoint3_endpointind`:
  - Complete converter audio-widget capability field set.
  - Complete converter format field set.
  - Complete channel/stream ID field set.
  - Partial digital converter field set, ending at `NON_AUDIO_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only structure is generated declaration order:

1. Finish the tail of a previous CRC0 input result group.
2. Define complete CRC1/input CRC, CRC0, and CRC1 result groups.
3. Define F2 input endpoint codec/pin fields.
4. Define F2 root/function codec fields.
5. Repeat a fixed stream register pattern for streams 0 through 15.
6. Repeat a large endpoint register pattern for endpoints 0 through 2.
7. Start endpoint 3 with converter-related fields.

Runtime behavior is indirect: driver code includes this header and uses the masks/shifts with register read-modify-write helpers. Field extraction and insertion rely on the mask/shift pairs being numerically consistent with hardware register layout.

## State Model

The macros describe hardware register state rather than local software state.

- CRC result registers are readback/status state for per-channel Azalia audio CRC values.
- Converter state includes audio stream format, stream ID/channel ID routing, digital converter flags, supported format/rate capability, stripe/ramp/GTC timing configuration, and presentation-time deltas.
- Pin state includes connector presence/sense, pin default configuration, channel allocation, multichannel enable/mute/channel IDs, HBR capability/enable, sink description fields, hot-plug/audio-enabled state, unsolicited response state, channel status override values, LPIB snapshots, and interrupt flags/masks/types.
- Stream state covers FIFO sizing and latency measurement counters per Azalia stream index.
- Function/root state covers codec identity, reset, power states, subordinate node count, group type, and supported audio formats.

These constants do not allocate or mutate state. They define the bit-level contract used by code that reads or writes MMIO/register-indirect state elsewhere.

## Dependencies

Direct dependencies visible in this chunk:

- Naming and layout depend on the broader generated register-header convention used by AMDGPU DCN ASIC headers: register names are paired with `__SHIFT` and `_MASK` macros.
- The address block comments such as `azf0controller_azinputcrc1resultind`, `azinputendpoint_f2codecind`, `azroot_f2codecind`, `azf0stream<N>_streamind`, and `azf0endpoint<N>_endpointind` imply matching address/register offset definitions elsewhere, likely in the corresponding `dcn_2_1_0_offset.h` or adjacent generated headers.
- Consumers need companion register address macros for the same register names. This file only supplies field metadata.
- Endpoint and stream groups are indexed by naming convention, not by C arrays or generated loops in this header.

The chunk has no includes, type dependencies, function calls, or macro expansions that depend on locally defined helper macros.

## Risks and Invariants

- Boundary incompleteness: this chunk starts at `AZALIA_INPUT_CRC0_CHANNEL6`, so `AZALIA_INPUT_CRC0_CHANNEL0..5` are outside the chunk. It also ends before the endpoint 3 digital converter macro group is complete.
- Generated-name correctness is critical. A typo in any register or field macro name would silently break driver code that references the expected generated symbol.
- Mask/shift consistency must be preserved. For example, channel/stream IDs use low nibbles (`0x0000000F`, `0x000000F0`), full counters use `0xFFFFFFFFL`, and high status bits such as presence, infoframe valid, and audio enabled use `0x80000000L`.
- Some field names include double semantic use of `MASK`, such as `AUDIO_ENABLED_MASK_MASK`, because the hardware field itself is named `AUDIO_ENABLED_MASK`. This is expected in generated headers but can look suspicious to manual reviewers.
- The `L` suffix may be signed-width-sensitive on unusual compilation targets, but this is normal for Linux register headers on supported architectures. Consumers should treat values as register masks, usually via unsigned register access paths.
- Repeated endpoint/stream blocks invite copy-generation drift. Endpoints 0, 1, and 2 are structurally identical in this chunk, while endpoint 3 is only partially present here.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to complete `AZALIA_INPUT_CRC0_CHANNEL0..5` and to identify the address block that owns `AZALIA_INPUT_CRC0_CHANNEL6/7`.
- The following chunk is needed to complete `AZF0ENDPOINT3_AZALIA_F0_CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER`, including masks after `NON_AUDIO_MASK`, and likely the remaining endpoint 3 register pattern.
- Companion offset/address definitions for all register names are outside this chunk. This report can identify field masks but cannot bind them to MMIO offsets by itself.
- Driver-side consumers that read/write these fields are outside this generated header segment. Cross-reference with AMD DCN Azalia/audio code is required to determine which fields are actively used, read-only, write-only, or firmware-owned.
