# Chunk Research: chunk_74ffebcccdb9_0078

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`, lines 188023-190503.

## Scope

This chunk is a generated DCN 3.2 register shift/mask header segment. It contains only preprocessor `#define` constants and register-name comment markers, not executable code. The slice covers 378 register comment blocks and 2097 field macros. It begins mid-register at the tail of `C20_PHY_CR3_RAWLANEAONX_DIG_TX_DCC_CTRL_RANGE_CODE`, then continues through CR3 raw-lane AON digital TX/RX calibration, adaptation, override, and signal-detect fields; two PIPE3 lane message-bus blocks for lane 0 and lane 1; and the start of the CR4 supervisor digital block through `C20_PHY_CR4_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_PWR_FSM_CFG_1`.

## APIs And Data Definitions

The public API is the macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit shift for a hardware field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field.

All values are integer constants with 16-bit style masks for C20 PHY internal registers, except the lane PIPE message-bus fields often use 8-bit masks. These definitions are intended to be consumed by AMDGPU/DC register helper macros or generated register tables, not called directly.

Major register groups in this chunk:

- `C20_PHY_CR3_RAWLANEAONX_DIG_TX_*`: TX DCC code, DCC differential/common-mode code, calibration bank selection, and `TX_DISABLE`.
- `C20_PHY_CR3_RAWLANEAONX_DIG_RX_STARTUP_*`, `RX_CONT_ALGO_CTL`, and `RX_FAST_FLAGS`: skip/fast controls for RX startup calibration, adaptation, continuous calibration, and power-up/VCO wait paths.
- `C20_PHY_CR3_RAWLANEAONX_DIG_RX_*_OFST`, `RX_SIGDET_CAL`, `RX_AFE_*`, `RX_DFE_*`: analog calibration offsets for VDAC/IDAC, signal detect, AFE/CTLE/VGA/buffer paths, DFE phase/data/bypass/error paths, and IQ calibration bounds.
- `C20_PHY_CR3_RAWLANEAONX_DIG_RX_DCC_*_BANK_[0-3]`, `RX_IQ_CAL_BANK_[0-3]`, `RX_CAL_DONE_BANK_[0-3]`: four calibration-bank sets for DCC range, full/half data, bypass, phase, IQ values, and full/half calibration done status.
- `C20_PHY_CR3_RAWLANEAONX_DIG_RX_ADPT_*`: adaptation result banks for ATT/VGA/CTLE/DFE taps/IQ/reference error, adaptation done bits, TX equalization threshold controls, and `RX_ADPT_CTL_0` through `RX_ADPT_CTL_28` full-width 16-bit control words.
- `C20_PHY_CR3_RAWLANEAONX_DIG_RX_OVRD_*`, `RX_IN_0`, `RX_OUT_0`, and `RX_PMA_OVRD_OUT_0`: RX disable, termination, signal detect, VREF, PMA termination, and output override fields.
- `C20_PHY_LANE0_PIPE3_UPCSLANE_PIPE_LPC_PHY_*` and matching `C20_PHY_LANE1_PIPE3_UPCSLANE_PIPE_LPC_PHY_*`: 8-bit lane message-bus fields for RX margining, elastic buffer, RX/TX controls, HDP TX controls, VDR read/write address/data windows, DP/HDMI/FRL rate selection, equalization overrides, recalibration, and deskew.
- `C20_PHY_CR4_SUP_DIG_*`: CR4 supervisor fields for ID code, refclk override, MPLLA/MPLLB divider and HDMI override, MPLLA/MPLLB PLL override and spread-spectrum configuration, ASIC input mirrors, RTUNE configuration/status/set values, bandgap/reference power-up timing, clock/reset state status, and the start of MPLLA power-control calibration/timing/tune/FSM fields.

## Control Flow

There is no C control flow in this chunk. Runtime control flow is created by downstream code that reads or writes registers using these masks and shifts.

The implied hardware sequences are visible from field naming:

- Calibration can be skipped, forced, selected by bank, or marked done through startup, continuous, DCC, IQ, and adaptation fields.
- Lane PIPE control exposes command/status style fields such as `START_MARGIN`, reset bits, `RX_EQ_TRAINING`, `RX_EQ_IN_PROGRESS`, `INVALID_REQUEST`, VDR read/write address/data pairs, and recalibration/deskew overrides.
- CR4 supervisor fields expose PLL/reference-clock sequencing through override-enable/value pairs, spread-spectrum fractional update fields, RTUNE set/status pairs, bandgap/reference power-up timing, and MPLLA FSM state/status bits.

## State And Dependencies

State represented by this chunk is hardware register state, not software-owned memory. Important dependencies are:

- Register offset definitions must come from the matching DCN 3.2 offset header, likely `dcn_3_2_0_offset.h`; this file supplies only field positions and masks.
- These masks depend on generated register names matching the consumer macro names exactly. A typo, width mismatch, or register-generation drift would break consumers at compile time or silently address the wrong bits if a macro is aliased incorrectly.
- CR3 RX calibration/adaptation state depends on bank selectors and done bits being interpreted with the corresponding banked DCC/IQ/adaptation value registers.
- PIPE3 lane 0 and lane 1 definitions are structurally duplicated; callers must select the lane-specific macro family consistently.
- CR4 supervisor and MPLL fields depend on hardware sequencing outside this header. Override enable bits pair with override value bits, and status/timing fields only make sense in the hardware PLL/power FSM context.

The local search found no direct non-header references to representative C20 PHY macros such as `C20_PHY_CR3_RAWLANEAONX_DIG_RX_STARTUP_CAL_ALGO_CTL_0` or `C20_PHY_CR4_SUP_DIG_MPLLA_MPLL_PWR_CTL_STAT` in the current tree. That suggests this chunk may currently be indirect generated metadata, reserved for low-level PHY access, or consumed by code not present in this subset.

## Risks

- Reserved-bit masks are defined throughout. Any read-modify-write user must preserve reserved bits unless hardware documentation explicitly permits clearing or setting them.
- Many fields use paired value/override-enable semantics. Setting an override value without its enable bit, or enabling an override with stale value bits, could leave PHY clocks, PLLs, termination, VREF, signal detect, or equalization in an unintended state.
- Calibration bank fields repeat across banks 0-3. Mixing a bank selector with another bank's result/done fields can corrupt calibration interpretation.
- Lane 0 and lane 1 PIPE3 macro names are nearly identical. Copy/paste errors can target the wrong lane.
- Some controls are destructive or link-disruptive by name, including RX/TX disable, destructive margining, recalibration force/skip, deskew override, clock gates, PLL skipcal/extcal, and fast wait/lock controls.
- The chunk begins and ends on register boundaries only partially: it starts after the comment for `TX_DCC_CTRL_RANGE_CODE` and ends at the comment for `MPLL_PWR_FSM_CFG_1` before its field definitions. Merged analysis must include neighboring chunks to avoid treating these as complete blocks.

## Unresolved Cross-Chunk References

- The opening `C20_PHY_CR3_RAWLANEAONX_DIG_TX_DCC_CTRL_RANGE_CODE` field block starts before line 188023. The preceding chunk owns its register marker and early field definitions.
- The ending `C20_PHY_CR4_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_PWR_FSM_CFG_1` marker appears at line 190503, but its shift/mask definitions are outside this chunk.
- Earlier CR3 TX calibration status and setup fields precede this chunk and are needed to understand the full TX calibration flow.
- Later CR4 MPLLA power FSM, MPLLB supervisor, and any remaining CR4/PHY definitions after line 190503 are needed to complete the PLL/power-control picture.
- The matching offset header and any generated register-list macros define how these field masks map to MMIO/message-bus addresses; they are outside this source slice.
