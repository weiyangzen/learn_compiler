# Chunk Research: chunk_819b9e3f04d0_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 69081-71029

## Scope

This chunk is the final portion of the DCN 3.0.0 shift/mask register header. It contains only preprocessor metadata: `#define` constants for register field shifts and masks plus comment labels naming register groups. There are no C functions, structs, enums, executable statements, or conditional branches inside the visible range.

The range starts mid-register-group inside `AZF0INPUTENDPOINT0_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES`, beginning at the `DP` shift and then listing the masks for that endpoint-0 pin capability register. It continues through endpoint 0 input-pin control fields, then defines complete repeated register field maps for `AZF0INPUTENDPOINT1` through `AZF0INPUTENDPOINT7`. The final visible line is the file's closing `#endif`.

## APIs And Macros Defined

- The chunk defines 1,750 `#define` constants with the naming pattern `AZF0INPUTENDPOINT<n>_<register>__<field>__SHIFT` and `AZF0INPUTENDPOINT<n>_<register>__<field>_MASK`.
- Endpoint 0 is partial in this range. Visible endpoint-0 fields cover the tail of input-pin capability masks and the input-pin control groups: unsolicited response, pin sense, widget control, multichannel enable banks, HBR, channel allocation, hot-plug control, unsolicited-response force, configuration default, LPIB snapshot/control, input status, and audio infoframe.
- Endpoints 1 through 7 each expose the same complete input endpoint macro set:
  - Input converter audio widget capabilities: channel capability, amplifier presence, amplifier override, format override, stripe, processing widget, unsolicited-response capability, connection list, digital, power control, LR swap, widget delay, and type.
  - Input converter format control: number of channels, bits per sample, sample base divisor, sample base multiple, sample base rate, and stream type.
  - Channel/stream mapping: channel ID and stream ID nibbles.
  - Digital converter control: `DIGEN`, validity/configuration bits, pre-emphasis/copy/non-audio/professional/channel-status fields, and `KEEPALIVE`.
  - Stream-format and supported-size/rate capability registers.
  - Input pin widget/capability fields for HDMI/DP-capable digital pins.
  - Input pin runtime controls for unsolicited responses, sense/presence, input enable, multichannel routing/mute/channel IDs, HBR, channel allocation, hot-plug audio enable, forced unsolicited payloads, default configuration, LPIB snapshots, input activity/status, and infoframe reporting.
- The line range also defines address-block comments for `azf0inputendpoint1_inputendpointind` through `azf0inputendpoint7_inputendpointind`, documenting the repeated indexed endpoint blocks.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual: register group comments are followed by matching shift constants and mask constants. Consumers include this header and use the constants at compile time to compose, extract, or update bitfields in memory-mapped DCN/Azalia audio registers.

The repeated endpoint sequence is deterministic. For endpoints 1-7, each address block starts with input converter parameter/control registers, then stream format/rate capability registers, then input pin parameter/control registers. Endpoint 0 is already in progress before line 69081, so its converter parameter/control and early pin capability fields are outside this chunk.

## State And Data Effects

- These macros have no direct side effects. They do not allocate storage, emit code, access hardware, or mutate state by themselves.
- The constants describe hardware register state layout for the AMD DCN 3.0.0 display audio input endpoints. When used by driver code, the masks and shifts govern reads/writes to fields such as audio stream format, stream/channel IDs, HBR enablement, hot-plug audio enablement, unsolicited-response signaling, LPIB snapshot state, and input infoframe status.
- Several fields are full-register or high-width masks, such as `STREAM_FORMATS_MASK` and `LPIB_MASK` at `0xFFFFFFFFL`, `IMPEDANCE_SENSE_MASK` at `0x7FFFFFFFL`, `PRESENCE_DETECT_MASK`/`INFOFRAME_VALID_MASK` at bit 31, and multichannel channel-ID masks spread across four-bit nibbles.
- Endpoint-specific macro prefixes encode the endpoint index. Driver code that selects endpoints dynamically must map the chosen endpoint to the correct macro/register address set elsewhere; these macros do not provide an indexed table or helper abstraction.

## Dependencies

- This header depends on normal C preprocessor inclusion and on its surrounding header guard, whose closing `#endif` is visible at line 71029.
- The values are useful only together with corresponding register address definitions, likely in adjacent AMD generated register headers for DCN 3.0.0, and with driver helper macros that apply `*_MASK`/`*_SHIFT` pairs to hardware register reads and writes.
- Semantic interpretation depends on AMD DCN/Azalia audio hardware contracts and the Linux AMDGPU/DC display audio code that consumes these field names.
- The chunk assumes the same generated naming convention used in the rest of `dcn_3_0_0_sh_mask.h`: comments name a register, and following `#define`s enumerate fields for that register.

## Risks And Invariants

- The range begins inside an endpoint-0 register group. A per-file merged report must combine this with the previous chunk to reconstruct the complete endpoint-0 input converter and pin capability definition set.
- Endpoints 1-7 appear mechanically repeated and should remain bit-identical except for the endpoint index in the macro prefix. Accidental divergence between repeated endpoint blocks would be hard to spot manually and could misprogram only one audio endpoint.
- Mask/shift pairs must stay synchronized. A wrong shift with a correct mask, or the reverse, can silently encode or decode fields incorrectly.
- Some fields occupy high bits or wide ranges, including bit 31 status/enable fields and full 32-bit masks. Signed integer handling in consumer code should use unsigned register types; the `L` suffix alone does not guarantee unsigned semantics.
- The input converter audio widget capability group includes `FORMAT_OVERRIDE`, while the input pin audio widget capability group in this chunk does not. Consumers should not assume every similarly named widget capability register has identical fields.
- This is generated hardware metadata. Manual cleanup, reformatting, or deduplication could break exact macro names expected by existing AMDGPU/DC register access code.

## Unresolved Cross-Chunk References

- The beginning of the file, the header guard opening, and earlier DCN 3.0.0 register field groups are outside this chunk.
- Endpoint 0's complete input endpoint definition starts before line 69081, including its converter fields and early `INPUT_PIN_PARAMETER_CAPABILITIES` shifts.
- Register address macros corresponding to these shift/mask names are outside this range.
- All C code that consumes these macros, including register read/write helpers and endpoint selection logic, is outside this chunk.
- The hardware documentation or generator source that produced these constants is not visible here, so field semantics are inferred from macro names and bit layouts only.
