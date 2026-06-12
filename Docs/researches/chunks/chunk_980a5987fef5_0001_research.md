# Chunk Research: chunk_980a5987fef5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 1-2228

## Scope

This chunk is the opening slice of the generated DCN 3.5.0 shift/mask header. It contains the AMD MIT-style license, opens the `_dcn_3_5_0_SH_MASK_HEADER` include guard, and defines bitfield `__SHIFT` and `_MASK` constants for early HDA/Azalia display-audio register groups.

The range is data-only C preprocessor content. It contains no functions, structs, enums, typedefs, inline helpers, executable statements, or direct register accesses. The visible definitions cover AZ controller ring-buffer/command fields, codec pin-control sink-identification fields, audio CRC channel fields, per-stream Azalia FIFO/latency fields for streams 0-15, and repeated AZF0 endpoint codec/converter/pin-control fields for endpoints 0-2 plus the first part of endpoint 3. The chunk ends at `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_2__IEC_60958_CS_SAMPLING_FREQUENCY_OVRRD_EN_MASK`; endpoint 3 continues after this range.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk has 2,203 `#define` lines: 1,101 `__SHIFT` constants, 1,101 `_MASK` constants, and the include-guard definition.
- It defines 419 unique register names in the requested range. Each field normally has a pair of constants: a bit position such as `0x8` or `0x1f`, and a mask such as `0x0000FF00L`, `0x80000000L`, or `0xFFFFFFFFL`.
- `AZCONTROLLER0_*` macros describe HDA controller CORB/RIRB queue pointers, DMA enable/status bits, immediate command/response fields, and DMA position-buffer base-address fields.
- `AZALIA_F2_CODEC_PIN_CONTROL_*` and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` expose sink manufacturer/product IDs, sink description length, port IDs, and one-byte sink-description slots.
- `AZALIA_INPUT_CRC{0,1}_CHANNEL{0-7}` and `AZALIA_CRC{0,1}_CHANNEL{0-7}` expose 32-bit CRC result fields for audio input/output channel groups.
- `AZF0STREAM0` through `AZF0STREAM15` repeat the same 14 field macros per stream: FIFO minimum/maximum size, maximum latency support, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, and `AZF0ENDPOINT2` each contribute a full visible endpoint block of 470 macros in this chunk. These include converter widget capabilities, converter format and stream/channel IDs, digital converter control, stream format/rate support, stripe/ramp/GTC fields, pin widget and pin capability fields, unsolicited response, pin sense, speaker/channel allocation, audio descriptors 0-13, multichannel controls, lipsync/HBR, sink info, hot-plug/audio enable status, format-change interrupts, IEC 60958 channel-status override fields, and related status fields.
- `AZF0ENDPOINT3` contributes 394 macros before the line-range cutoff, ending within the IEC 60958 channel-status override sequence.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by compile-time token-pasting helpers in DCN 3.5 display code.

The typical consuming flow is:

1. DCN 3.5 code includes `dcn_3_5_0_offset.h` for register offsets and this `dcn_3_5_0_sh_mask.h` for field positions and masks.
2. Register-table macros pass a register token and field token to helpers such as `SF(...)`, `FD_MASK(...)`, and `FD_SHIFT(...)`.
3. Token pasting forms names like `AZF0ENDPOINT0_AZALIA_F0_CODEC_ENDPOINT_INDEX__AZALIA_ENDPOINT_REG_INDEX_MASK` or `...__SHIFT`.
4. The resulting constants initialize shift/mask tables used by MMIO read-modify-write helpers.

For example, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` includes this header and initializes audio shift/mask data through `DCE120_AUD_COMMON_MASK_SH_LIST(__SHIFT)` and `DCE120_AUD_COMMON_MASK_SH_LIST(_MASK)`. `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c` also includes this header and initializes DMUB register masks and shifts with `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)`.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes by itself.
- Its constants become compile-time data used by register accessors to isolate, extract, or update specific hardware fields.
- Consumer-visible state affected by these constants includes HDA/Azalia command and response rings, immediate codec command status, DMA position buffers, stream FIFO sizing and latency counters, audio CRC values, endpoint codec capability reporting, audio stream format, channel assignment, speaker allocation, sink metadata, hot-plug/audio enable state, format-change status, lipsync/HBR state, and IEC 60958 channel-status overrides.
- Full-width fields use `0xFFFFFFFFL` masks with shift `0x0`; byte/nibble/bit fields use narrower masks. Consumers are expected to combine these masks with shifts rather than reinterpret them as standalone values.
- The repeated endpoint and stream blocks encode instance-specific state through the macro prefix. Reusing endpoint 0 field constants for another endpoint would compile in some table shapes but could bind the wrong hardware register or field.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; field masks in this chunk are meaningful only when paired with the correct register offsets.
- Direct DCN 3.5 consumers include:
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`
- Helper macros outside this chunk define the token-pasting contract, including `BASE(...)`, `SF(...)`, `FD_MASK(...)`, `FD_SHIFT(...)`, `REG_OFFSET_EXP(...)`, and register-list macros such as `AUD_COMMON_MASK_SH_LIST_BASE(...)` and `DMUB_DCN35_FIELDS()`.
- Semantic enum values for some audio codec fields are declared outside this header, including generated SoC enum material such as `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`.
- The actual MMIO update behavior lives in AMD display register helper code and audio/DMUB/resource implementations, not in this generated mask header.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently update the wrong hardware bit while preserving C compilation.
- Every field in this chunk is represented as a `SHIFT`/`MASK` pair. Pairing must remain exact; changing a field name in only one of the two macros breaks token-pasting consumers.
- Numeric suffixes in repeated stream and endpoint prefixes are semantic instance IDs, not cosmetic text. Copy/paste drift between `AZF0STREAM0` through `AZF0STREAM15` or `AZF0ENDPOINT0` through later endpoint blocks can corrupt per-instance audio programming.
- Full-width masks and zero shifts are intentional for 32-bit data/result fields; validators should not treat repeated `0xFFFFFFFFL` masks as suspicious by default.
- Several fields intentionally use sparse or high-bit masks, such as `AUDIO_ENABLED` at bit 31 and IEC 60958 override-enable bits. Any conversion to smaller integer types or signed arithmetic would be risky.
- This line range opens but does not close the include guard. It is not a standalone compilable header fragment.
- The chunk boundary cuts through a repeated endpoint block. Local completeness checks will report `AZF0ENDPOINT3` as incomplete unless they account for continuation in the next chunk.

## Unresolved Cross-Chunk References

- Lines after 2228 contain the remainder of `AZF0ENDPOINT3`, later endpoint blocks, other DCN 3.5 shift/mask families, and the final `#endif`.
- `AZF0ENDPOINT4` and later endpoint definitions are outside this chunk; endpoint-count assumptions cannot be finalized from this range alone.
- Some related indexed endpoint and stream register fields appear much later in this same header, including `AZF0ENDPOINT*_AZALIA_F0_CODEC_ENDPOINT_INDEX/DATA` and `AZF0STREAM*_AZALIA_STREAM_INDEX/DATA`; they are not visible in this chunk except through consumer references.
- The matching register offsets and base-index values are in `dcn_3_5_0_offset.h`, outside this chunk.
- Runtime call paths that program the audio controller, endpoint codec state, and DMUB/audio tables are outside the chunk, so this report can identify field surfaces but not all conditions under which each field is written.
