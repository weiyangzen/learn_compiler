## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD NBIO ASIC register bitfield mask header. The visible region contains only C preprocessor `#define`s: each hardware register field gets a `__SHIFT` value and a corresponding `_MASK`, mostly for 16-bit PHY register words.

Important visible symbol families are under `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_*`, covering lane 3 of a Synopsys/DWC E12MP PHY instance. The macros describe RX equalization, RX CDR/VCO calibration and status, TX/RX power-state controls, LBERT test controls, RX adaptation controls, analog TX/RX override/status registers, and raw common memory windows. Examples include fields for `EQ_ATT_LVL`, `EQ_DFE_TAP*`, `RX_VCO_CAL_DONE`, `TX_P*_ANA_*`, `RX_P*_ANA_*`, `RX_ANA_LOS`, and many `RAWCMN_DIG_MEM_CMN*_B*_R*__DATA` full-word masks.

There is no executable code, type definition, function, include, or local dependency visible in this chunk. The practical dependency is on downstream C code using these names with register read/modify/write helpers from elsewhere. The `L` suffix on masks makes these long integer constants, and the repeated `SHIFT`/`MASK` convention lets callers compose values without hard-coded bit positions.

Integration-wise, this file acts as ABI-relevant hardware description data for the AMD DRM driver’s NBIO register access layer. Consumers should treat the names and bit layouts as hardware contract, not application logic. The visible raw memory entries use uniform `DATA_SHIFT 0x0` and `DATA_MASK 0xFFFFL`, suggesting direct 16-bit register slots rather than structured fields.

Risks are mostly maintenance and correctness risks typical of generated register headers: a single incorrect mask or shift can silently program the wrong PHY bit. Reserved fields are explicitly named and masked, so callers should avoid writing nonzero values into them unless the hardware spec requires it. Some field names appear hardware-source-specific or awkward, such as `shor_en_reg`; these should not be normalized without checking the generator/spec. The chunk starts and ends mid-file, so file guards, includes, and adjacent register address definitions are not visible here.

Study notes: read this alongside the matching address header and the register access helpers. Track the common pattern `FIELD = (value << FIELD__SHIFT) & FIELD_MASK`, and watch for multi-register values split across suffixes like `ATTEN_13_0`, `ATTEN_29_14`, and `ATTEN_34_30`.
