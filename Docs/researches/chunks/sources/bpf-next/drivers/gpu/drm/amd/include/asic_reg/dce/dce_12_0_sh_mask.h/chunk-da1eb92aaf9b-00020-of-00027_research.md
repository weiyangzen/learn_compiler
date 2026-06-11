## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a generated bitfield-definition slice for AMD DCE 12.0 display PHY hardware. It defines `__SHIFT` and `__MASK` macros for combo-PHY/UNIPHY register fields, not executable logic. The visible areas cover `DC_COMBOPHYPLLREGS1/2/3_*`, `DC_COMBOPHYCMREGS2/3/4_COMMON_*`, `DC_COMBOPHYTXREGS2/3_*`, and `DCIO_UNIPHY2/3/4_UNIPHY_MACRO_CNTL_RESERVED*`, with address-block comments delimiting hardware sub-blocks.

Important symbols/configuration:
- Naming is systematic: `<REGISTER>__<field>__SHIFT` and `<REGISTER>__<field>_MASK`.
- PLL control groups define frequency programming and calibration fields such as `FREQ_CTRL0..3`, `BW_CTRL_COARSE/FINE`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE0/1`, and `DFT_OUT`.
- Common combo-PHY groups expose fused and board-tuning data: `COMMON_FUSE1/2/3`, `COMMON_MAR_DEEMPH_NOM`, `COMMON_LANE_PWRMGMT`, `COMMON_TXCNTRL`, `COMMON_LANE_RESETS`, `COMMON_ZCALCODE_CTRL`.
- TX lane groups repeat per lane with `CMD_BUS_TX_CONTROL_LANE*`, `MARGIN_DEEMPH_LANE*`, and `CMD_BUS_GLOBAL_FOR_TX_LANE*`, plus many `TX_DISP_RFU*` placeholders.
- Large runs of `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` are full-width reserved register definitions, suggesting raw address coverage rather than intended feature programming.

Dependencies/integration role:
- These macros depend on matching register-offset/address headers and driver code that packs/unpacks MMIO register values.
- The repeated instance numbering (`2`, `3`, `4`) maps the same logical PHY structure onto different hardware blocks; lane-numbered TX macros further specialize per-lane programming.
- This header is hardware-contract data: exact masks/shifts are ABI-like for the driver/hardware boundary, and binary-tooling relevant because any mismatch changes programmed bits.

Risks:
- Reserved/RFU fields dominate much of the slice; writing them incorrectly can cause undefined hardware behavior.
- The file is highly repetitive, so instance/lane mixups are easy: `*_LANE0` vs `*_LANE1`, and `REGS2` vs `REGS3` vs `REGS4`.
- Full-width `0xFFFFFFFFL` masks on reserved entries provide no semantic guidance; callers must know whether those registers are safe to touch.
- Because this is declarative hardware metadata, silent errors are hard to detect at compile time and typically surface only as display-link bring-up or stability failures.

Study notes:
- Use address-block comments first to orient: `dcio_uniphy*`, `dc_combophycmregs*`, `dc_combophytxregs*`, `dc_combophypllregs*`.
- The `COMMON_*` groups look like shared PHY calibration/config, `TX_*` groups are lane-local transmitter controls, and `PLL_*` groups are clock-generation/lock logic.
- `OBSERVE*` and `DFT_OUT` are debug/visibility oriented; `FUSE*` and `ZCALCODE_CTRL` are manufacturing/calibration oriented.
- This chunk is only a partial view, so conclusions should stay limited to field-layout definitions visible here.
