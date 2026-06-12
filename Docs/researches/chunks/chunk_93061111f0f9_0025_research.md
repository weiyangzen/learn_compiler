# Chunk Research: chunk_93061111f0f9_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 53429-53464

## Scope

This chunk is the final block of the DCN 3.5.1 generated shift/mask header. It defines C preprocessor constants for Azalia function 0 endpoint 5, endpoint 6, and endpoint 7 register fields, then closes the include guard with `#endif`.

## APIs and Exposed Macros

The chunk exposes no functions, structs, or runtime APIs. Its interface is a set of `#define` constants used by register-access code to encode or decode bit fields.

Endpoint 5:

- `AZF0ENDPOINT5_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT` is `0x0`.
- `AZF0ENDPOINT5_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS_MASK` is `0x00000001L`.

Endpoint 6:

- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_INDEX__SHIFT` is `0x0`; mask `0x0000003FL`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__SUPPORTS_AI__SHIFT` is `0x6`; mask `0x00000040L`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_PACKET_ENABLE__SHIFT` is `0x7`; mask `0x00000080L`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE__SHIFT` is `0x8`; mask `0x00000300L`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE_DEPENDENT_BYTE0__SHIFT` is `0x10`; mask `0x00FF0000L`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE_DEPENDENT_BYTE1__SHIFT` is `0x18`; mask `0xFF000000L`.
- `AZF0ENDPOINT6_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT` is `0x0`.
- `AZF0ENDPOINT6_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS_MASK` is `0x00000001L`.

Endpoint 7:

- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_INDEX__SHIFT` is `0x0`; mask `0x0000003FL`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__SUPPORTS_AI__SHIFT` is `0x6`; mask `0x00000040L`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_PACKET_ENABLE__SHIFT` is `0x7`; mask `0x00000080L`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE__SHIFT` is `0x8`; mask `0x00000300L`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE_DEPENDENT_BYTE0__SHIFT` is `0x10`; mask `0x00FF0000L`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE_DEPENDENT_BYTE1__SHIFT` is `0x18`; mask `0xFF000000L`.
- `AZF0ENDPOINT7_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT` is `0x0`.
- `AZF0ENDPOINT7_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS_MASK` is `0x00000001L`.

## Control Flow

There is no executable control flow. The only preprocessor flow visible in this chunk is the final `#endif`, which closes the `_dcn_3_5_1_SH_MASK_HEADER` include guard opened at the top of the file. Consumers include this header and use the constants during compilation.

## State and Data Model

The constants describe bit positions and masks for memory-mapped hardware registers:

- `AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` packs ACP metadata into a 32-bit register-like value. The fields cover a 6-bit ACP index, single-bit AI support and ACP packet enable flags, a 2-bit ACP type, and two 8-bit type-dependent payload bytes.
- `AZALIA_F0_ENDPOINT_FGCG_REP_DIS` exposes a single bit at bit 0, named `ENDPOINT_FGCG_REP_DIS`, for endpoints 5 through 7 in this range.

The chunk itself owns no mutable software state. Any state changes occur only in external register accessors that combine these masks with register offsets and hardware read/write helpers.

## Dependencies

Direct dependencies are implicit:

- This file depends on its include guard context and on consumers treating the `L`-suffixed hex literals as register masks.
- The corresponding register addresses are not in this file. For the same DCN 3.5.1 ASIC register set, endpoint 5-7 `AZALIA_F0_ENDPOINT_FGCG_REP_DIS` offsets are visible in `dcn_3_5_1_offset.h`.
- No DCN 3.5.1 offset macro for endpoint 5-7 `AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` was visible in the quick local references for this exact ASIC header, though similarly named offsets exist in other DCN generations such as 4.2.0.

## Risks

- These are generated hardware definitions; changing any numeric mask or shift can silently corrupt register programming.
- Endpoint 6 and endpoint 7 duplicate the same field layout as earlier endpoints. Manual edits risk introducing endpoint-specific skew that would be hard to detect at compile time.
- The `ACP_TYPE_DEPENDENT_BYTE1` mask uses the top byte, `0xFF000000L`. Callers using signed 32-bit intermediates may need care when shifting or comparing values involving bit 31.
- The line range begins after endpoint 5 ACP data masks and includes only endpoint 5 `FGCG_REP_DIS`; endpoint 5 ACP field definitions are cross-chunk context and should not be inferred as complete from this chunk alone.

## Unresolved Cross-Chunk References

- Endpoint 5 `AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` shift/mask definitions begin before this chunk and are required to document endpoint 5 ACP data completely.
- Endpoint 0-4 definitions precede this chunk and likely establish the repeated endpoint layout pattern.
- Runtime users that call register access helpers are outside this header and must be inspected separately to determine when ACP data fields or `ENDPOINT_FGCG_REP_DIS` are read, written, or left unused.
- The matching address/base/index macros for each register live in offset/base/index headers outside this chunk; those files are needed to connect these masks to concrete MMIO addresses.
