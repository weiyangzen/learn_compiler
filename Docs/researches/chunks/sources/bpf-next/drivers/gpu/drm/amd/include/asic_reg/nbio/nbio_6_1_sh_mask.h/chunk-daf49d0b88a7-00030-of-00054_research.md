## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header. It defines `#define` constants for `__SHIFT` and `_MASK` values used to pack, extract, or update fields in NBIO / DWC E12MP PHY registers. The visible portion is entirely preprocessor data, with no functions, types, includes, or executable logic.

Important symbol families are long register-qualified macro names such as `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ANA_RX_*`, `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_ANA_TX_*`, `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_ANA_RX_*`, and many `RAWCMN_DIG_MEM_CMN{2,3,4}_B*_R*` entries. Each register block typically has a comment naming the register, then one or more `FIELD__SHIFT` macros and matching `FIELD_MASK` macros. Most masks are 16-bit values with an `L` suffix, for example `0xFFFFL`, `0x00F0L`, or `0xFF00L`.

The visible register fields cover PHY lane 3 analog/digital receive calibration, DAC control, AFE attenuation/VGA/CTLE, scope/slicer controls, IQ phase adjustment, status fields, TX override/power/clock/termination/boost settings, RX power/termination/calibration/ATB measurement controls, and raw common memory data slots. The `RAWCMN_DIG_MEM_*` blocks are repetitive 16-bit `DATA` fields indexed by common-memory group, bank, and row.

Dependencies are implicit: consumers must know the corresponding register addresses from another header or table, because this chunk only supplies shift and mask constants. Integration is likely through register access helpers that combine an address macro with these field masks/shifts to read-modify-write hardware registers.

Risks: the file is highly mechanical and easy to corrupt with manual edits. A wrong shift or mask can silently write the wrong hardware bit. The chunk begins mid-definition (`fine ...`), so this is only a partial view and cannot establish file guards, provenance comments, include ordering, or complete macro coverage. Reserved-field masks are present and should generally not be written unless surrounding driver code explicitly requires it.

Study notes: treat these macros as ABI-like hardware descriptions, not normal tunable constants. When tracing usage, search by the register prefix and by individual field names such as `RX_ANA_CAL_DAC_CTRL`, `RX_AFE_OVRD_EN`, `TX_ANA_LOOPBACK_EN`, or `RAWCMN_DIG_MEM_CMN`. Matching `_MASK` and `__SHIFT` pairs are the key units to understand.
