## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is the tail of an AMD DCN 3.5 register shift/mask header. It defines preprocessor constants for Azalia HDMI/DisplayPort audio endpoint register fields, specifically endpoint 4 through endpoint 7 ACP data fields and an endpoint fine-grain clock-gating repeat-disable bit.

Important visible symbols:

- `AZF0ENDPOINT{4..7}_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__...__SHIFT`
- `AZF0ENDPOINT{4..7}_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__..._MASK`
- `AZF0ENDPOINT{4..7}_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT`
- `AZF0ENDPOINT{4..7}_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS_MASK`

The ACP data layout is repeated identically across endpoints 4-7:

- `ACP_INDEX`: bits `0:5`, mask `0x0000003F`
- `SUPPORTS_AI`: bit `6`, mask `0x00000040`
- `ACP_PACKET_ENABLE`: bit `7`, mask `0x00000080`
- `ACP_TYPE`: bits `8:9`, mask `0x00000300`
- `ACP_TYPE_DEPENDENT_BYTE0`: bits `16:23`, mask `0x00FF0000`
- `ACP_TYPE_DEPENDENT_BYTE1`: bits `24:31`, mask `0xFF000000`

`ENDPOINT_FGCG_REP_DIS` is a single-bit field at bit `0`, mask `0x00000001`, repeated for each visible endpoint.

Dependencies are purely macro-level: this header likely depends on consumers using AMD register access helpers that combine `*_SHIFT` and `*_MASK` constants to encode/decode hardware register fields. No functions, structs, includes, or runtime logic are visible in this chunk.

Integration role: this file is part of AMD GPU DRM ASIC register metadata. These constants allow DCN/Azalia audio code to program or inspect endpoint-specific hardware registers without hard-coded bit arithmetic in driver logic.

Risks and cautions:

- These values are ABI/hardware-contract sensitive; incorrect shifts or masks can silently program the wrong hardware bits.
- The endpoint blocks are highly repetitive, so copy/paste drift is a realistic maintenance risk.
- The chunk begins mid-line with `x8`, indicating this is a partial tail view; earlier context may contain the opening include guard and endpoint 0-3 definitions.
- The file ends with `#endif`, so this chunk includes the close of the header guard but not its opening condition.

Study notes: treat this as generated or vendor-sourced register definition material. Review consumers by searching for the exact endpoint macro prefixes or for generic AMD bitfield helpers that accept `MASK`/`SHIFT` pairs.
