## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

- **Purpose:** This chunk is a pure register-bitfield definition header for AMD DCE 12.0 display hardware. It defines `__SHIFT` and `*_MASK` macros for programming MMIO registers, not executable logic. The visible slice covers display output blocks for `DIG6` TMDS, `DP6` DisplayPort, `DCIO_UNIPHY{0,1}`, `DC_COMBOPHYCMREGS{0,1}`, `DC_COMBOPHYTXREGS{0,1}`, and `DC_COMBOPHYPLLREGS{0,1}`.

- **Important symbols/configuration:**
  - `DIG6_*`: TMDS/DIG lane/audio control fields such as `DIG6_TMDS_CTL*_GEN_CNTL`, `DIG6_DIG_LANE_ENABLE`, and `DIG6_AFMT_CNTL`.
  - `DP6_*`: DP link, pixel format, MSA, video timing, stream enable, secondary packet, MST/MSE, DPHY training, CRC, scrambling, and fast-training controls. These macros expose the control surface for DP bring-up and link maintenance.
  - `DCIO_UNIPHY{0,1}_UNIPHY_MACRO_CNTL_RESERVED*`: large runs of 32-bit reserved fields. These appear to preserve register map completeness rather than expose meaningful software knobs.
  - `DC_COMBOPHYCMREGS{0,1}_COMMON_*`: common PHY calibration/fuse/power/reset/impedance settings, including fuse-derived overrides and lane reset/power management.
  - `DC_COMBOPHYTXREGS{0,1}_*LANE{0..3}`: per-lane TX power, deemphasis/margin, boost, link speed, and assorted RFU slots.
  - `DC_COMBOPHYPLLREGS{0,1}_*`: PHY PLL frequency control, bandwidth, calibration, loop behavior, regulator config, and observe/DFT fields.

- **Dependencies:** The file is data-only and depends on external register access code to read/write actual MMIO registers. Its naming scheme implies it pairs with separate address definitions and bitfield composition helpers elsewhere, but those are not visible in this chunk.

- **Integration role:** This header is part of the hardware-software ABI inside the AMD display driver stack. Driver code uses these masks/shifts to assemble register values for link training, lane enablement, PHY power-up, PLL programming, audio packet control, and DP/TMDS mode switching. The heavy repetition across lane indices and PHY instances suggests generated silicon-interface metadata intended to keep software aligned with the ASIC register spec.

- **Risks:**
  - The chunk is **partial at both ends**: it starts mid-definition (`TERN2__SHIFT`) and ends mid-macro (`DC_COMBOPHYPLLREGS1_OBSERVE0__loc...`), so local completeness cannot be assumed.
  - Reserved/RFU fields are abundant; writing them incorrectly in consumer code would be high risk.
  - The file has many near-identical macros differing only by lane or instance suffix; copy/paste misuse across `0/1` instances or `LANE0..3` is an obvious maintenance hazard.
  - Several fields control low-level PHY/PLL behavior (`zcalcode`, `slew_rate_ctl`, `freq_ctrl`, `cal_ctrl`, `loop_ctrl`); incorrect bit packing here would likely produce silent hardware bring-up failures.

- **Study notes:**
  - Treat this as a generated register contract, not hand-authored logic.
  - Read by block: `DIG6` for TMDS output, `DP6` for DP transport, `UNIPHY/COMBOPHY*` for physical-layer analog/digital plumbing.
  - The repeated `__SHIFT` plus `*_MASK` pairing is the key pattern: software typically inserts/extracts field values by combining both.
  - For understanding behavior, the most semantically rich areas in this slice are `DP6_*` and `DC_COMBOPHYPLLREGS*`; the long `RESERVED`/`RFU` runs are mostly map filler.
