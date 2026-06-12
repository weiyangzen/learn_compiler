# Chunk Research: chunk_a55702bf6490_0084

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 202468-204865

## Scope

This chunk is a generated DCN 3.2.0 shift/mask header slice for AMD display PHY C20/CR4 registers. It contains C preprocessor constants only: no structs, functions, enums, inline helpers, includes, or executable statements.

The range starts in the middle of the `C20_PHY_CR4_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P0` bitfield definition and continues through lane-3 digital RX power, VCO calibration, CDR/DPLL, adaptation, statistics, IQ correction, and analog-transfer RX controls. It then switches to raw-lane0 digital TX PCS/FW/IRQ/control/PMA fields, raw-lane0 RX PCS fields, and ends in the middle of `C20_PHY_CR4_RAWLANE0_DIG_RX_FW_XF_OVRD_IN_1`.

The visible macro inventory is 2,162 `#define` lines: 1,083 `__SHIFT` constants and 1,079 `_MASK` constants across 237 register-name prefixes. The mismatch is caused by chunk boundaries, not necessarily by broken source.

## APIs And Data Defined

The API surface is the generated field-name convention:

- `C20_PHY_CR4_<block>__<field>__SHIFT` gives the low-bit position for a field.
- `C20_PHY_CR4_<block>__<field>_MASK` gives the field mask, usually a 16-bit value with `L` suffix.
- Comment lines such as `//C20_PHY_CR4_LANE3_DIG_RX_ADPTCTL_ADPT_CFG_0` mark each register group.

Major visible register families:

- Lane-3 RX power control: `RX_PSTATE_P0`, `P0S`, `P1`, `P2`, `RX_PWRUP_TIME_0/1`, `RX_CTL`, and `RX_STATUS`. These define analog bleeder/AFE/clock/CDR/deserializer/DFE/bypass enables, pstate-specific reset and continuous calibration bits, timing fields, fast-enable flags, and power-state status.
- Lane-3 RX VCO and CDR/DPLL: `RX_VCO_CAL_CTRL_0..2`, `RX_VCO_CAL_TIME_0/1`, `RX_VCO_STAT_0..2`, `RX_CDR_CDR_CTL_0..4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and DPLL frequency bounds. These expose calibration counters, bin/coarse-search status, CDR frequency tune, LF gain, lock thresholds, lock status, and bounds.
- Lane-3 RX adaptation control: `RX_ADPTCTL_ADPT_CFG_0..12`, reset and status registers for ATT/VGA/CTLE/DFE taps 1-5, slicer controls, DFE data/error/bypass VDAC offsets, DCC IDAC offsets, fast flags, and SSM configuration/final-code fields.
- Lane-3 RX statistics and IQC: `RX_STAT_*` match/control/count/load-value/calibration-clock fields and `RX_IQC_CTL_*` reset/config/status fields for IQ correction behavior.
- Lane-3 analog transfer RX controls: `DIG_ANA_XF_RX_*` override/status/config fields for RX control, power, signal-detect calibration, VCO override, analog calibration, AFE tuning, scope/slicer, IQ/IQC bypass and data overrides, loopback, termination, analog status, AFE overrides, and `ANA_CREG00..11` configuration words.
- Raw-lane0 TX PCS/FW/IRQ/control/PMA: `RAWLANE0_DIG_TX_PCS_XF_*`, `TX_FW_XF_*`, `TX_IRQ_CTL_*`, `TX_CTL_*`, and `TX_PMA_XF_*` define reset/request/ack handshakes, pstate/LPD/rate/width/data/clock/MPLL fields, loopback and link-number controls, context configuration, interrupt mask/enable/status/clear bits, TX FSM controls, clock control, termination code, firmware power-up completion, MPLL restart-calibration control, and PMA lane/supervisor override fields.
- Raw-lane0 RX PCS/FW start: `RAWLANE0_DIG_RX_PCS_XF_*` and the beginning of `RAWLANE0_DIG_RX_FW_XF_OVRD_IN_0/1` define RX reset/request/ack, pstate/LPD/data/invert/CDR/adaptation/margin/recal/loopback/context fields and RX PCS equalization context settings.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in compile-time register-field access patterns elsewhere in the driver.

The typical consuming flow is:

1. Display or PHY code includes the matching DCN 3.2.0 offset and shift/mask headers.
2. Register helper macros paste a register and field name into `C20_PHY_CR4_...__SHIFT` and `..._MASK` constants.
3. The caller reads or writes a 16-bit/32-bit register value through MMIO/indirect PHY helpers.
4. The helper uses the mask and shift to isolate, insert, or compare a field.

The visible `OVRD_EN`, `SELF_CLEAR_DISABLE`, `*_IRQ_CLR`, `RESET`, `REQ`, `ACK`, and status fields describe hardware state machines and handshakes, but the chunk itself only defines bit positions for code that drives those flows.

## State And Data Effects

- The chunk has no mutable C state and performs no hardware access by itself.
- Its constants describe hardware state fields used by consumers to program or observe the PHY.
- Consumer-visible state includes RX/TX power enables, pstate and low-power requests, VCO/CDR/DPLL calibration state, DFE/CTLE/VGA adaptation parameters, slicer and VDAC offsets, IQ correction and statistical counters, TX/RX handshakes, loopback controls, IRQ latches and clear bits, PMA controls, and analog status/configuration fields.
- Many registers pair a value bitfield with a corresponding override-enable bit, for example `*_OVRD_EN`. Consumers must set both consistently when forcing hardware state.
- Several registers contain self-clearing action bits or clear bits, such as adjustment clocks and `*_IRQ_CLR`; incorrect writes can unintentionally clear latched hardware events.

## Dependencies

- This file depends on its generated offset companion for register addresses, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`.
- Consumers depend on AMD display register helper macros that combine an offset macro, a mask macro, and a shift macro for `REG_GET`, `REG_SET`, `REG_UPDATE`, or related PHY access helpers.
- The raw-lane and lane-3 naming convention must match register lists in DCN 3.2 display/PHY code. The header itself does not include those lists, but token-pasting users require exact names.
- Hardware semantics come from the DCN 3.2.0 ASIC register database. This chunk provides bit layout data, not the behavioral rules for when each bit is safe to program.

## Risks And Invariants

- Exact generated values are the main invariant. A one-bit shift or mask error can redirect writes within a PHY register and cause display link training, power sequencing, calibration, IRQ handling, or loopback behavior to fail.
- Macro names are API, not decoration. Token-pasting consumers will break at compile time if names change and may misprogram hardware if a copied name points at the wrong field.
- The chunk boundary splits two register groups. `RX_PSTATE_P0` begins before this range, and `RAWLANE0_DIG_RX_FW_XF_OVRD_IN_1` continues after it; local completeness checks must account for adjacent chunks.
- There is a visible naming anomaly in `RX_PSTATE_P2`: the bleeder field is named `RX_P0_ANA_BLEEDER_EN` while the surrounding P2 fields use `RX_P2_*`. This may be an upstream generated-name quirk, but it is a high-risk spot for manual edits or automated consistency checks.
- Reserved masks such as `RESERVED_15_*` must not be repurposed without hardware documentation. Some consumers may preserve reserved bits on read-modify-write.
- Many override groups use adjacent value/enable bit pairs. Writing only the value field without its enable field, or leaving an override enable set after a test path, can create persistent PHY misconfiguration.
- IRQ clear fields are separate from IRQ status fields. Clear-bit masks must not be treated as status bits by generic tooling.
- The same conceptual flow appears in PCS and FW transfer variants; copying between `PCS_XF` and `FW_XF` names can compile while targeting the wrong control path.

## Unresolved Cross-Chunk References

- Lines before 202468 contain the beginning of `C20_PHY_CR4_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P0`, including the first shift definitions for fields not visible here.
- Lines after 204865 contain the remaining masks for `C20_PHY_CR4_RAWLANE0_DIG_RX_FW_XF_OVRD_IN_1` and later raw-lane0 RX firmware/control register groups.
- The matching register offsets, base indexes, and any indirect-addressing rules are outside this chunk in the generated offset header and surrounding DCN register infrastructure.
- The actual code paths that consume these fields, including PHY power sequencing, link training, adaptation/calibration, IRQ handling, and debug/stat collection, are outside this header slice.
- The generator input or ASIC database is not visible, so field-name anomalies and reserved-bit layouts cannot be independently validated from this chunk alone.
