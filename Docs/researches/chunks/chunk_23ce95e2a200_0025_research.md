# Chunk Research: chunk_23ce95e2a200_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 53441-53485

## Scope

This chunk is the final section of a generated AMD DCN 3.5.0 register shift/mask header. It contains preprocessor constants for Azalia function 0 endpoints 5, 6, and 7, specifically ACP data fields and the endpoint fine-grain clock-gating repeat-disable field. The chunk ends with the file-level `#endif` for the header guard or conditional include wrapper.

There are no C functions, structs, enums, inline helpers, or runtime statements in this range.

## APIs

The public API surface is a set of `#define` constants consumed by register access code:

- `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE__SHIFT`, `ACP_TYPE_DEPENDENT_BYTE0__SHIFT`, and `ACP_TYPE_DEPENDENT_BYTE1__SHIFT` define bit positions 8, 16, and 24 for endpoint 5 ACP data fields.
- `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_INDEX_MASK`, `SUPPORTS_AI_MASK`, `ACP_PACKET_ENABLE_MASK`, `ACP_TYPE_MASK`, `ACP_TYPE_DEPENDENT_BYTE0_MASK`, and `ACP_TYPE_DEPENDENT_BYTE1_MASK` define the endpoint 5 ACP data bit masks.
- `AZF0ENDPOINT5_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT` and `_MASK` define a one-bit endpoint 5 repeat-disable field at bit 0.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__...` defines the complete endpoint 6 ACP data shift and mask set: index bits 0-5, `SUPPORTS_AI` bit 6, `ACP_PACKET_ENABLE` bit 7, `ACP_TYPE` bits 8-9, byte 0 bits 16-23, and byte 1 bits 24-31.
- `AZF0ENDPOINT6_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__...` defines the endpoint 6 one-bit repeat-disable field.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__...` repeats the same ACP data layout for endpoint 7.
- `AZF0ENDPOINT7_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__...` defines the endpoint 7 one-bit repeat-disable field.

These macros are intended to be paired with register-address macros from companion generated headers or earlier chunks, then used by AMDGPU/DCN register read-modify-write helpers to isolate or compose field values.

## Control Flow

There is no runtime control flow. The preprocessor simply binds symbolic names to integer constants during compilation.

The only preprocessor control-flow visible in the chunk is the closing `#endif` at line 53485. Its opening directive is outside the requested range, so this chunk only confirms that the header's conditional region terminates here.

## State And Side Effects

The chunk defines no storage and performs no side effects. It contributes compile-time constants only.

The implied hardware state represented by these constants is:

- ACP data layout for Azalia F0 codec pin-control registers on endpoints 5, 6, and 7.
- A one-bit `ENDPOINT_FGCG_REP_DIS` control for endpoints 5, 6, and 7.

Any actual state mutation occurs in consumers that use these masks and shifts to read or write memory-mapped GPU audio/display registers. Those consumers are outside this chunk.

## Dependencies

This chunk depends on the surrounding generated register-header ecosystem:

- Register address definitions for `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7` are not present here and must come from companion offset headers or earlier sections of this file family.
- Field access macros or helper functions that combine `*_SHIFT` and `*_MASK` constants are outside this chunk.
- The numeric layout must match the ASIC register specification for DCN 3.5.0 Azalia endpoint ACP data registers.
- The final `#endif` depends on an opening include guard or conditional compilation directive before this range.

No external libraries or runtime symbols are referenced directly.

## Risks And Edge Cases

- The chunk begins mid-endpoint-5 definition set. Endpoint 5 `ACP_INDEX__SHIFT`, `SUPPORTS_AI__SHIFT`, and `ACP_PACKET_ENABLE__SHIFT` are likely in the previous chunk, so endpoint 5 is incomplete if this range is read in isolation.
- Endpoint 6 and endpoint 7 have complete visible ACP data shift/mask pairs, but their register offsets are not visible here.
- The masks use `L` suffixes. On normal kernel targets this is harmless, but any nonstandard use in narrower compile-time contexts should preserve the intended 32-bit values, especially `0xFF000000L`.
- A copy/paste or generator error would be easy to miss because endpoint 5, 6, and 7 definitions intentionally repeat the same bit layout with only the endpoint number changed.
- The final `#endif` means appending additional generated definitions after this range would require reopening or moving the surrounding guard.

## Unresolved Cross-Chunk References

- The earlier lines for endpoint 5 ACP data shifts are outside this chunk.
- The opening preprocessor directive matched by the final `#endif` is outside this chunk.
- The register offset/header definitions that name the corresponding endpoint registers are outside this chunk.
- Consumers that interpret `ACP_TYPE`, `ACP_TYPE_DEPENDENT_BYTE0`, `ACP_TYPE_DEPENDENT_BYTE1`, and `ENDPOINT_FGCG_REP_DIS` are outside this chunk, so the semantic meaning of field values is not visible here.
