## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCE 12.0 display PHY hardware. It contains only `#define` constants, primarily `__SHIFT` and `__MASK` pairs, for combo PHY common registers, per-lane TX registers, PLL registers, and large reserved UNIPHY control ranges. The visible portion covers repeated hardware instances `4`, `5`, and `6`, segmented by `addressBlock` comments such as `dce_dc_dc_combophytxregs4_dispdec` and `dce_dc_dcio_uniphy5_dispdec`.

Important symbols/configuration:
- Naming convention is uniform: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK`.
- Common combo-PHY fields include fuse/calibration and lane-global controls:
  - `DC_COMBOPHYCMREGS[4-6]_COMMON_FUSE{1,2,3}`
  - `..._COMMON_MAR_DEEMPH_NOM`
  - `..._COMMON_LANE_PWRMGMT`
  - `..._COMMON_TXCNTRL`
  - `..._COMMON_LANE_RESETS`
  - `..._COMMON_ZCALCODE_CTRL`
- Per-lane TX programming is duplicated for lanes `0..3` in `DC_COMBOPHYTXREGS[4-6]_*`, with key fields like:
  - `CMD_BUS_TX_CONTROL_LANEx`: `tx_pwr`, `tx_pg_en`, `tx_rdy`
  - `MARGIN_DEEMPH_LANEx`: `txmarg_sel`, `deemph_sel`, `tx_margin_en`
  - `CMD_BUS_GLOBAL_FOR_TX_LANEx`: `link_speed`, `gang_mode`, `pcs_clken`, `tx_boost_adj`, `tx_binary_ron_code_offset`
- PLL programming appears in `DC_COMBOPHYPLLREGS[4-6]_*`, exposing frequency synthesis and calibration knobs:
  - `FREQ_CTRL0..3`, `BW_CTRL_COARSE/FINE`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE0/1`, `DFT_OUT`
- `DCIO_UNIPHY5_*` and `DCIO_UNIPHY6_*` are almost entirely `UNIPHY_MACRO_CNTL_RESERVED*` full-width placeholders, each with a 32-bit reserved mask.

Dependencies and integration role:
- This file is effectively a hardware ABI description: driver code can use these constants to pack/unpack MMIO register fields without hardcoding bit positions.
- It has no runtime logic, types, or inline helpers; it depends only on the C preprocessor and on surrounding driver code knowing the corresponding register addresses.
- The `addressBlock` comments matter for integration because the same field shapes recur across different PHY instances, so callers must select the correct instance-specific register namespace.

Risks:
- The near-identical repetition across instances `4/5/6` and lanes `0..3` makes copy/paste or wrong-block selection easy.
- Reserved/RFU definitions cover full 32-bit words in many places; careless writes could program undocumented bits.
- Because this is mask metadata only, correctness depends entirely on matching it with the right register address and read/modify/write discipline.
- The chunk ends mid-file, so any conclusions should be limited to these visible blocks only.

Study notes:
- Treat the file as mechanically generated hardware metadata, not hand-authored logic.
- The fastest way to understand usage is to group by subsystem:
  - Common PHY tuning: `CMREGS`
  - Lane TX control: `TXREGS`
  - Clocking/PLL: `PLLREGS`
  - Reserved macro control windows: `DCIO_UNIPHY*`
- The repeated instance patterns suggest a scalable driver model where one programming sequence is parameterized by PHY instance and lane.
