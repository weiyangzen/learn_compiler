# Chunk Research: chunk_08a45b7075ef_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 49493-51888

## Scope

This chunk is a generated-style DCN 3.1.2 register bitfield mask/shift section for AMD display HPO DisplayPort stream, packet, metadata, and SYM32 encoders. It contains only C preprocessor `#define` constants plus generated register/address-block comments. There are no functions, structs, enums, include directives, runtime branches, or writable software objects in this range.

The range starts inside `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`: the register comment and the first two shift definitions are immediately before line 49493, while this chunk contains the remaining shifts and masks. The range ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9`: only the first eight shift definitions are visible, and the remaining shifts plus all masks continue after line 51888.

## APIs And Macro Surface

The public API surface is a large set of bitfield macros following the AMD generated register-header convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these field macros with register offsets from `dcn_3_1_2_offset.h` and register-helper macros such as `FD_MASK`, `FD_SHIFT`, `REG_GET`, `REG_SET`, and `REG_UPDATE`. This chunk contains 2,140 visible `#define` lines and 226 generated comment lines.

Major visible register families:

- Tail of `DP_SYM32_ENC0`: completion of `SDP_GSP_CONTROL14`, followed by SDP stream control, audio SDP control, metadata packet control, MSA/VBID/video stream control, panel replay tunneling optimization, video CRC controls/results/status, memory power control, and spare bits.
- Complete HPO stream encoder instance 1 groups: `DP_STREAM_ENC1_*`, `APG1_*`, `DME7_*`, `VPG7_*`, and `DP_SYM32_ENC1_*`.
- Complete HPO stream encoder instance 2 groups: `DP_STREAM_ENC2_*`, `APG2_*`, `DME8_*`, `VPG8_*`, and `DP_SYM32_ENC2_*`.
- HPO stream encoder instance 3 groups through the requested end: complete `DP_STREAM_ENC3_*`, `APG3_*`, `DME9_*`, `VPG9_*`, and the start of `DP_SYM32_ENC3_*` through partial `SDP_GSP_CONTROL9`.

Repeated patterns dominate the chunk. `DP_STREAM_ENC<n>` defines clock enables, pixel/audio stream mux selectors, FIFO reset/status/calibration fields, and spare bits. `APG<n>` defines audio packet generator reset, enable, stream ID, CRC, status, FIFO overflow, memory power, and spare fields. `DME7`/`DME8`/`DME9` define metadata requestor, enable, stream type, double-buffer pending/taken/clear/disable, transmission-missed status/clear, and memory-power fields. `VPG7`/`VPG8`/`VPG9` define generic packet data access, frame/immediate update bits and pending bits for generic packets 0-14, conflict status/clear, memory power, ISRC data access, and MPEG info fields. `DP_SYM32_ENC<n>` defines enable/reset/status, pixel-to-symbol FIFO state, MSA and pixel-format double-buffering, MSA data words, HBlank minimum width, GSP packet controls 0-14, SDP/audio/metadata controls, VBID/MSA/video stream controls, panel replay, CRC, memory power, and spare bits.

## Control Flow

There is no direct runtime control flow in this chunk. The control behavior is indirect and hardware-facing:

1. A DCN 3.1 source file includes `yellow_carp_offset.h`, `dcn_3_1_2_offset.h`, and this `dcn_3_1_2_sh_mask.h` header.
2. Register-table or helper macros paste a symbolic register and field name into the generated `reg...`, `..._MASK`, and `...__SHIFT` macro names.
3. Register helpers combine offsets, base-index data, masks, and shifts to read, write, or update hardware MMIO registers.
4. Hardware state machines then react to programmed fields such as encoder reset, stream enable, FIFO reset, double-buffer update, packet one-shot trigger, CRC enable, metadata DB clear, audio FIFO overflow clear, or memory-power force/disable.

Several fields imply sequencing requirements even though no sequencing code is present here. Examples include reset/reset-done pairs, enable/status pairs, double-buffer enable/pending/taken bits, update/pending bits, clear-on-write status bits, one-shot send triggers, and FIFO calibration/status bits.

## State Modeled By The Macros

The chunk models hardware register state, not software-owned state. Important state categories include:

- HPO DP stream encoder state: clock enable/clock-on status, pixel and audio source mux selection, FIFO enable/reset/read level/read clock, FIFO active/error/reset-done status, and FIFO calibration values.
- Audio packet generator state: APG reset, enable, DP audio stream ID, channel-count override, audio-info source, CRC channel/count/result, audio/HBR enable status, FIFO overflow status/clear, output active, and APG memory power state.
- Metadata engine state: metadata HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, transmission-missed status/clear, and DME memory power policy.
- Video packet generator state: indexed generic packet data bytes, ISRC data bytes, per-generic-packet frame/immediate update requests and pending status, generic lock/conflict state, MPEG info bytes, update bit, and VPG memory power state.
- SYM32 encoder state: encoder enable/reset/done, pixel-to-symbol FIFO enable/reset/done/overflow, pixel encoding/depth, MSA words, HBlank minimum symbol width, GSP scheduling and payload controls, SDP stream/audio/metadata controls, VBID compressed-stream flag timing, video stream enable/status/deferred disable, panel replay tunneling optimization, video CRC results/valid bit, and memory power state.

The constants themselves are immutable compile-time data. Their state effect occurs only when in-tree or generated consumers use them to construct masks and shifts for MMIO access.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` provides the corresponding `reg...` register offsets and `reg..._BASE_IDX` values. For example, `regDP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`, `regDME7_DME_CONTROL`, and `regDP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` are defined there.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c` include this header alongside the DCN 3.1.2 offset header.
- `reg_helper.h` and DC register helper infrastructure provide the token-pasting and MMIO access macros that turn these constants into field reads/writes.
- ASIC base definitions from `yellow_carp_offset.h` and related generated base macros are needed to resolve absolute addresses. This chunk only defines bit positions within registers.
- Closely related generated headers for other ASIC versions, such as DCN 3.2.x, 3.5.1, and 4.x, expose similar field layouts but are separate hardware contracts.

## Risks And Invariants

- Exact generated-map fidelity is the primary invariant. A wrong mask or shift can silently program the wrong bitfield while still compiling.
- Boundary-split records must not be validated as complete in isolation. `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` is missing its comment and first two shifts in this chunk; `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` is missing later shifts and all masks.
- The macro names are part of the exported API. Token-pasting consumers depend on the exact register prefix, instance number, double-underscore convention, and `_MASK`/`__SHIFT` suffixes.
- Repeated instance blocks are easy to corrupt by copy/paste or generation mistakes. Instance numbers map across multiple naming domains: stream encoders 1-3, APG1-3, DME7-9, VPG7-9, and SYM32 encoders 1-3.
- Many fields use paired or status/control semantics. Setting a value bit without its enable bit, clearing a status bit unintentionally, or ignoring a pending bit can change hardware sequencing.
- Several masks occupy high bits such as `0x80000000L` or broad fields such as `0xFFFF0000L`; downstream arithmetic should operate on unsigned register values and field-width-limited inputs.
- The `L`-suffixed hexadecimal constants and generated alignment should be preserved by formatters or regeneration tooling.

## Unresolved Cross-Chunk References

- Lines before 49493 contain the start of `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`, including `GSP_VIDEO_CONTINUOUS_TRANSMISSION_ENABLE__SHIFT` and `GSP_IDLE_CONTINUOUS_TRANSMISSION_ENABLE__SHIFT`.
- Lines after 51888 complete `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` and continue with later `DP_SYM32_ENC3` GSP controls and the rest of the header.
- Register offset/base-index definitions are outside this chunk in `dcn_3_1_2_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- Field encoding meanings beyond bit position and mask, such as enumerated pixel encoding values, FIFO error encodings, power-state encodings, payload-size values, and metadata stream type values, are not documented in this range.
- The runtime code that orders reset, enable, double-buffer, CRC, packet update, and memory-power operations is outside this header.
