## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

Partial header chunk defining register bitfield shift and mask macros for AMD DCN 3.5.1 Azalia F0 endpoint audio-related controls.

**Purpose:** Provides preprocessor constants for decoding or composing register fields for `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`, plus the tail of endpoint 4. These are hardware register field definitions, not executable logic.

**Important symbols/configuration:**
- `AZF0ENDPOINT{5,6,7}_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__*__SHIFT`
- `AZF0ENDPOINT{5,6,7}_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__*_MASK`
- Fields covered:
  - `ACP_INDEX`: bits `0:5`, mask `0x0000003f`
  - `SUPPORTS_AI`: bit `6`, mask `0x00000040`
  - `ACP_PACKET_ENABLE`: bit `7`, mask `0x00000080`
  - `ACP_TYPE`: bits `8:9`, mask `0x00000300`
  - `ACP_TYPE_DEPENDENT_BYTE0`: bits `16:23`, mask `0x00ff0000`
  - `ACP_TYPE_DEPENDENT_BYTE1`: bits `24:31`, mask `0xff000000`
- `AZF0ENDPOINT{5,6,7}_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT`
- `AZF0ENDPOINT{5,6,7}_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS_MASK`

**Dependencies:** No includes or external dependencies are visible in this chunk. These macros are intended to be consumed by C code or generated register access helpers elsewhere.

**Integration role:** This file likely participates in AMD GPU display/audio register programming by supplying stable symbolic names for hardware bit positions. The repeated endpoint-specific definitions let driver code target individual Azalia codec endpoints while using identical field layouts.

**Risks:** Because these constants map directly to hardware ABI/register layout, incorrect masks or shifts would cause silent misprogramming. The repeated endpoint blocks are mechanically similar, so copy-generation errors are a plausible maintenance risk. The `L` suffix makes constants `long`, which is common in these headers but can matter in type-sensitive macro expressions.

**Study notes:** The visible endpoint blocks are structurally identical; only the endpoint number changes. When researching use sites, search for the full macro prefixes such as `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` and for generic field names like `ACP_PACKET_ENABLE` to find register programming paths.
