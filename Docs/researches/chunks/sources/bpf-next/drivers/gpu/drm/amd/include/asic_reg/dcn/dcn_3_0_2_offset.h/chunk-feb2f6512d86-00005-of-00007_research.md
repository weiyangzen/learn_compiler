## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

**Purpose:** Partial register-offset map for AMD DCN 3.0.2 display hardware. This chunk is a pure macro table: each hardware register gets an `mm...` offset define plus a matching `..._BASE_IDX`, grouped by `addressBlock` comments and annotated base addresses.

**Important symbols/configuration:** The chunk covers repeated per-instance blocks for display pipes and link outputs:
`VPG3/4/5_*`, `AFMT3/4/5_*`, `DME3/4_*`, `DIG3/4/5_*`, `DP3/4/5_*`, then global display I/O and GPIO/AUX blocks (`DCIO_*`, `DC_GPIO_*`, `PHY_AUX_*`, `AUXI2C_*`), DSC engines and perfmon blocks (`DSC_TOP0-4_*`, `DSCCIF0-4_*`, `DSCC0-4_*`, `DC_PERFMON19-24_*`), writeback (`DWB_*`), and MPC composition blocks (`MPCC0-4_*`, `MPCC_OGAM0/1_*`). The `_BASE_IDX` values are mostly `2` here, but MPC/OGAM entries switch to `3`, so callers must use the correct register base space.

**Dependencies:** This header has no executable logic and depends only on the C preprocessor. In practice, these offsets are meant to be paired with separate field-definition headers and MMIO register access code; the visible file itself does not provide masks, shifts, structs, or helpers.

**Integration role:** It is ABI-adjacent hardware description data for display driver code that programs HDMI/DP links, audio/infoframe packet generators, DSC compression blocks, writeback, GPIO/AUX/DDC plumbing, and MPC blending/gamma stages. The repeated naming/offset patterns across instances show how one driver implementation can target multiple identical hardware blocks by swapping instance-specific register symbols.

**Risks:** Wrong offsets or wrong `BASE_IDX` usage would silently target the wrong hardware block. The repetition across `DIGx/DPx/DSCx/MPCCx` families makes copy/paste mistakes hard to spot. This chunk is also incomplete: it begins mid-definition and ends with a truncated `#de`, so any analysis must treat it as a partial view, not a full register map.

**Study notes:** Read by subsystem family rather than linearly. The clearest structure is:
`DIGx/DPx` for link output and transport,
`VPGx/AFMTx` for packet/audio formatting,
`DCIO/DC_GPIO/PHY_AUX` for external wiring/control,
`DSC*` for compression,
`DWB*` for writeback,
`MPCC*` and `MPCC_OGAM*` for composition/color processing.
The `addressBlock` comments and monotonically increasing offsets are the main clues for hardware module boundaries.
