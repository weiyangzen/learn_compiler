## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit lane/PHY control registers under `DPCSSYS_CR3_LANE0_*` and `DPCSSYS_CR3_LANE1_*`. There is no executable logic in the visible chunk; its purpose is to give driver code symbolic names for MMIO register packing/unpacking.

Important symbols are organized by register comment blocks, with paired `__SHIFT` and `_MASK` definitions. The visible chunk covers lane 0 transmit power/control/status areas, then a large lane 1 block including ASIC override inputs/outputs, TX/RX power states, VCO calibration, CDR, adaptation control, statistic counters, MPHY controls, analog TX/RX overrides, and analog status. Typical fields include `REQ`, `PSTATE`, `RATE`, `WIDTH`, `DATA_EN`, `RESET`, `ACK`, `RX_VCO_CAL_DONE`, `RX_DPLL_FREQ`, `DFE_TAP*`, `CTLE_*`, `TX_MAIN_CURSOR`, `TX_PRE_CURSOR`, and `TX_POST_CURSOR`.

The dependency model is preprocessor-only: consumers include this header and combine masks/shifts with register read/write helpers elsewhere in the AMD DRM display stack. The naming convention encodes register path, field name, and whether the constant is a shift or mask. The constants are ABI/binary-tooling relevant because incorrect values can cause hardware programming mismatches, broken display link training, PHY calibration failures, or unreliable diagnostics.

Integration role is low-level hardware description. Higher-level DCN code likely uses these symbols through generated register accessor macros or table-driven register programming, but this chunk alone does not show those consumers. Lane duplication is important: lane 0 and lane 1 fields are mostly structurally mirrored, but not identical in visible scope because lane 1 includes RX power, VCO/CDR/adaptation, MPHY, and analog RX definitions not shown for lane 0 in this chunk.

Risks:
- The chunk starts mid-definition (`_CR3_LANE0...`) and ends mid-file at `RX_TERM_CODE_MASK 0x003F`, so file guards, includes, and trailing constants are not visible.
- These values are hand-unfriendly generated data; typo-level changes are high risk.
- Reserved fields are explicitly defined and should generally not be written casually.
- Some register fields span multiple words, such as `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, requiring coordinated handling.
- Several override-enable pairs exist; setting data bits without corresponding `*_OVRD_EN` fields may have no effect, while setting override bits incorrectly can bypass normal hardware sequencing.

Study notes:
- Treat each comment line as the register boundary and the following defines as its field map.
- Most masks are 16-bit and use an `L` suffix, consistent with register-width constants.
- Power-state blocks encode enable sequencing for analog reference, VCM hold, clocks, reset, serial/data enable, RX detect, VBOOST, and DCC calibration.
- RX-related lane 1 blocks expose calibration/adaptation status and controls: VCO calibration, DPLL bounds, CDR SSC gain values, CTLE/VGA/DFE adaptation thresholds, DAC selector registers, and statistic counters.
- For code review, verify field shift/mask consistency mechanically rather than manually; this file is best validated against the hardware register source or generator output.
