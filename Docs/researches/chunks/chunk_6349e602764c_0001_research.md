# Chunk Research: chunk_6349e602764c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 1-2216

## Scope and Role

This chunk is the opening portion of a generated AMD DCN 3.5.1 register field header. It contains no C functions, structs, enums, or runtime branches. Its API surface is a large set of preprocessor constants that describe register field bit positions and masks for DCN 3.5.1 hardware blocks, especially Azalia/HD-audio controller, stream, and endpoint registers.

The file starts with MIT licensing, a 2024 AMD copyright notice, and the include guard `_dcn_3_5_1_SH_MASK_HEADER`. Within the requested range there are 2,212 visible `#define` entries: one include-guard define, 1,107 `__SHIFT` field-position constants, and 1,104 `_MASK` constants.

## APIs and Macro Families

The visible API convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a hardware register.
- `<REGISTER>__<FIELD>_MASK`: already-positioned mask for the same field.

These names are consumed by register helper macros such as `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)`, visible in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, where `DMUB_DCN35_FIELDS()` populates runtime register-mask and shift tables from this header.

Major visible macro groups:

- Lines 6-68: `AZCONTROLLER0_*` CORB/RIRB command and response ring fields, immediate command/response fields, and DMA position-buffer base-address fields.
- Lines 70-114: `AZALIA_F2_CODEC_PIN_CONTROL_*` and `SINK_DESCRIPTION*` fields for manufacturer/product IDs, sink description length, port IDs, and 18 one-byte sink description registers.
- Lines 116-178: `AZALIA_INPUT_CRC*` and `AZALIA_CRC*` channel CRC fields for channels 0-7 in CRC banks 0 and 1.
- Lines 180-402: `AZF0STREAM0` through `AZF0STREAM15` stream latency/FIFO fields. Each stream repeats FIFO min/max/latency support fields plus latency reset, worst-case latency count, cumulative latency count, and cumulative request count.
- Lines 404-873: complete `AZF0ENDPOINT0` audio endpoint field set.
- Lines 874-1343: complete `AZF0ENDPOINT1` audio endpoint field set.
- Lines 1344-1813: complete `AZF0ENDPOINT2` audio endpoint field set.
- Lines 1814-2216: beginning of `AZF0ENDPOINT3`, ending mid-register at `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4__IEC_60958_CS_SAMPLING_FREQUENCY_COEFF_MASK`.

Each complete endpoint block in this chunk defines fields for converter widget capabilities, converter format, channel/stream ID, digital converter status/control, supported stream formats and sample/bit rates, stripe control, ramp rate, GTC embedding and deltas, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget output enable, speaker/channel allocation, audio descriptors 0-13, multichannel enable/mute/channel IDs, lipsync, HBR, sink info, hotplug control, forced unsolicited response, configuration defaults, multichannel enable2/mode, IEC 60958 channel-status override bytes, association info, digital output active status, LPIB snapshots, coding type, format-change status, wireless-display identification, remote keepalive, and audio enabled/disabled/format-change interrupt status fields.

## Control Flow

There is no executable control flow in this chunk. Compile-time control is limited to the include guard. Runtime control flow is delegated to consumers that include this header and pair these constants with register offsets, register-list macros, and helper macros.

Important consumer pattern visible outside the chunk:

- `dmub_srv_dcn351_regs_init()` includes `dcn_3_5_1_offset.h` and this mask header, then expands register-list macros to initialize offset, mask, and shift tables for DMUB/DCN 3.5-family fields.
- DCN 3.5.1 IRQ and resource code includes this header so shared register helpers can address fields by symbolic names.

## State and Data Semantics

This chunk has no mutable software state. It models hardware register state by declaring stable bit-layout constants. Correctness depends on each `__SHIFT` matching its corresponding `_MASK`; consumers typically use the pair to encode or decode field values.

Notable state represented by visible fields:

- CORB/RIRB ring pointers, reset bits, DMA enables, memory-error/status bits, response interrupt configuration, and ring-size capabilities.
- Immediate command write/read status fields, including busy and result-valid state.
- DMA position-buffer enable and base-address alignment bits.
- Audio stream FIFO sizing and latency counter state for 16 streams.
- Audio endpoint converter and pin state, including stream format, stream/channel routing, digital audio flags, presentation time/GTC embedding, hotplug/audio enable, sink metadata, channel/speaker allocation, multichannel routing, IEC 60958 channel-status override fields, LPIB snapshots, keepalive, and audio event interrupt status.

The masks are literal constants with `L` suffixes. Many full-width fields use `0xFFFFFFFFL`; narrower fields use already-shifted masks such as `0x00F00000L`, so callers should not shift the mask again unless their helper API explicitly expects that convention.

## Dependencies and Integration Points

Visible direct dependencies are only the C preprocessor and the surrounding AMD register-header convention. This header is not self-sufficient for register access; it must be paired with:

- DCN 3.5.1 offset definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`.
- Register-list or field-list macros from DCN/DMUB code that enumerate which symbolic fields to materialize.
- Register helper macros such as `FD_MASK`, `FD_SHIFT`, and hardware register read/write wrappers.

Direct includes found in the repository:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`

Nearby ASIC generations contain matching macro families, for example `dcn_3_5_0_sh_mask.h`, `dcn_3_6_0_sh_mask.h`, and `dcn_4_2_0_sh_mask.h`. This suggests the file is generated from hardware register descriptions and should usually be updated by regenerating the ASIC register headers rather than hand editing.

## Risks

- Because the header is generated and very large, manual edits risk silent hardware programming bugs. A one-bit shift/mask mismatch can corrupt unrelated fields in MMIO writes.
- Repeated endpoint blocks are highly similar. Copy/paste or generation drift between endpoints can be hard to review visually.
- The visible chunk starts at the file header but ends inside the `AZF0ENDPOINT3` IEC 60958 override sequence. Any analysis of endpoint 3 completeness requires the next chunk.
- Consumers that include multiple ASIC mask headers in one translation unit may hit macro-name collisions because register-field macro names are not namespaced by file beyond the register prefix. The include graph should keep only the intended ASIC generation visible for a given source.
- The macros encode hardware semantics but not access rules. Write-one-to-clear, read-only, sticky, or side-effectful behavior must be understood from register specs or higher-level driver code, not from this mask header alone.

## Unresolved Cross-Chunk References

- `AZF0ENDPOINT3` is incomplete in this chunk. Lines after 2216 should contain the remaining masks for `CODEC_CS_OVERRIDE_4`, further `CODEC_CS_OVERRIDE_*` fields, and likely the rest of the endpoint-3 pin/audio status block, mirroring endpoints 0-2.
- The file-wide include guard closing `#endif` is outside this chunk.
- Later chunks are needed to determine how many additional Azalia endpoints are defined and where this header transitions from audio/Azalia fields to other DCN 3.5.1 display blocks.
- Whole-file validation should compare this chunk with adjacent chunks and with `dcn_3_5_1_offset.h` to ensure every field-list consumer has matching offset, mask, and shift definitions.
