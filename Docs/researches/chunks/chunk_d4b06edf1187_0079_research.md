# Chunk Research: chunk_d4b06edf1187_0079

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 190504-192915

## Scope

This chunk is a generated AMD DCN 3.2 mask/shift header slice. It contains preprocessor constants for C20 PHY CR4 register bit fields, not executable C. The exported surface is `#define` macros whose names encode the hardware block, register, field, and whether the value is a `__SHIFT` or `_MASK`.

The range contains 2,164 `#define` lines and 248 visible register comment sections. It starts at `C20_PHY_CR4_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_PWR_FSM_CFG_1`, after `MPLL_PWR_FSM_CFG_0` in the prior chunk, and ends inside `C20_PHY_CR4_LANE0_DIG_ANA_XF_TX_STAT_EQ_OVRD_0` after the field shifts but before the matching masks.

## APIs And Data Defined

The chunk defines bitfield helper macros for several C20 PHY CR4 domains:

- `SUP_DIG_MPLLA_MPLL_PWR_CTL`: tail of MPLLA power FSM coarse-start/coarse-limit controls, additional power-up timing fields, calibration override enables, and SSC fractional/ramp/config controls.
- `SUP_DIG_MPLLB_UPLL_PWR_CTL` and `SUP_DIG_MPLLB_SSC`: MPLLB calibration override, power FSM/status bits, lock/stable/gearshift/powerdown timing fields, analog DAC status, output delay, and spread-spectrum override/config fields.
- `SUP_DIG_ANA_XF`: analog interface status and override surfaces for bandgap/reference/rtune/supervisor controls, MPLLA and MPLLB analog output controls, PMIX integer/fractional controls, tune override fields, and supervisor analog CREG fields.
- `SUP_DIG_ANA_XF_MPLLA_ANA_CREG*` and `SUP_DIG_ANA_XF_MPLLB_ANA_CREG*`: analog CREG bitfields for PLL enable/calibration/reset overrides, measurement, ATB selection, gear-shift controls, PLL/VREG/control loop tuning, phase/lock controls, and reserved register slices.
- `RAWCMN_DIG_*`: common digital controls for PHY reset, clock gating, MPLL init-cal/SSC/HDMI/rtune control, MPLL on/off timing, ATE ALU address/data/flags/accumulator, firmware/static/config status, common calibration status, async clock override, recalibration bank override, fractional update triggers, config version, CTLE offsets, CREG access, context selection, supervisor context config, and MPLLA/MPLLB context PLL parameters.
- `RAWCMN_DIG_AON_*`: always-on SRAM power gate/bootload controls, MPLLA/MPLLB tune banks and done bits, recalibration state, power-gating overrides, supervisor input/output handshakes, common calibration status, RTUNE per-lane RX/TX values, SRAM addresses/versioning, firmware stop/clock controls, APB timeout config, AON supervisor status, metadata/SRAM recovery address fields.
- `LANE0_DIG_ASIC_*`: lane and TX ASIC override/input/output fields for loopback, transceiver mode, TX ready/reset/invert/data/req/LPD/P-state/rate/width, MPLLB selection, RX detect, TX disable/beacon/boost/equalization, DCC controls, status overrides, and miscellaneous TX override fields.
- `LANE0_DIG_TX_PWRCTL_*`, `LANE0_DIG_TX_DCC_CTL_*`, `LANE0_DIG_TX_STAT_*`, `LANE0_DIG_TX_CLK_ALIGN_*`, `LANE0_DIG_TX_LBERT_*`, and `LANE0_DIG_TX_FIFO_CTL`: lane-0 TX power state bitfields, power-up timing, control/status, DCC offset/status fields, statistics/sample counters, clock-alignment controls/status, LBERT pattern fields, level-calculation status, and FIFO controls.
- `LANE0_DIG_ANA_XF_TX_*`: lane-0 TX analog override fields for MPLLA/MPLLB/word clocks, reset, serial/data enable, refgen, VCM hold, VREG/bleeder/boost/RXDET/reference selection, termination-code override, DCC enable/config/calibration controls, and the beginning of TX equalization override fields.

Within the requested line range there are 1,086 `__SHIFT` definitions and 1,080 `_MASK` definitions. The mismatch is expected from the chunk boundary: the final register block starts six shift definitions for `TX_STAT_EQ_OVRD_0`, while its mask definitions continue after line 192915.

## Control Flow

There is no local runtime control flow and no preprocessor conditionals in this range. The only ordering is generated register-map order:

1. Finish the MPLLA power/SSC and define MPLLB power/SSC field groups.
2. Define supervisor analog transfer/status/override and analog CREG field groups.
3. Define common RAWCMN digital, context, PLL configuration, AON tuning, calibration, SRAM, supervisor, and APB/status field groups.
4. Start lane-0 ASIC/TX digital, TX power, DCC, statistic, clock alignment, LBERT, FIFO, and TX analog-transfer field groups.

Runtime control flow is in consumers that include this header and combine these shifts/masks with companion register offsets to read, modify, write, or poll hardware registers.

## State And Data Effects

This chunk declares no storage and directly mutates no driver or hardware state. Its constants indirectly determine hardware behavior when register helpers pack field values or extract status bits.

Affected hardware state includes MPLLA/MPLLB PLL power sequencing, calibration, recalibration, fractional/SSC configuration, analog interface overrides, always-on firmware/SRAM/power-gating handshakes, supervisor clock/power requests, lane-0 TX mode/rate/width/equalization/DCC controls, TX power-state sequencing, and diagnostic/status counters.

Fields named `*_OVRD_EN`, `*_OVRD_VAL`, `*_DONE`, `*_INIT`, `*_ACK`, `*_REQ`, `*_STATUS`, `*_RESET`, `*_CAL`, `*_CLK_EN`, `*_PWR_*`, and `*_SELF_CLR_DISABLE` are behaviorally sensitive. Consumers must preserve hardware access semantics from the register spec; this header only supplies bit positions and masks, not whether a bit is read-only, write-one-clear, self-clearing, sticky, or sequenced.

## Dependencies

- Companion DCN 3.2 register offset headers provide the actual MMIO register addresses corresponding to these field names.
- AMDGPU DCN register helper macros depend on each field having a matching `__SHIFT` and `_MASK` definition when using generated `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent bitfield helpers.
- The file depends on AMD's generated hardware register database. The source text does not independently validate field legality, reset values, write restrictions, or hardware sequencing.
- Higher-level DC link/PHY code is responsible for selecting CR4, MPLLA/MPLLB, lane instance, power state, link rate, HDMI/DP mode, and calibration path before applying these constants.
- The naming convention is part of the API: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers can rely on the shared prefix to pair masks with shifts and offsets.

## Risks And Invariants

- Manual edits are high risk because all macros are hardware ABI data. A wrong bit position or mask can compile cleanly while programming the wrong analog, PLL, power, or lane-control bit.
- Shift/mask pairing is a key invariant. Most visible fields have both macros in this chunk, but `C20_PHY_CR4_LANE0_DIG_ANA_XF_TX_STAT_EQ_OVRD_0` is split by the end boundary.
- Many fields are mirrored across MPLLA/MPLLB or tune-bank indexes. Parallel names must not be assumed interchangeable; A/B PLLs and bank 0-3 selections target different hardware paths.
- Reserved masks occupy significant portions of many 16-bit register definitions. Consumers should avoid writing arbitrary values into reserved fields during read-modify-write operations.
- Always-on (`AON`) power, firmware-stop, APB-timeout, SRAM, metadata, and recovery address fields sit on control paths that can affect PHY initialization and low-power transitions.
- Lane-0 TX controls mix functional signals, analog overrides, DCC calibration, equalization, clock alignment, statistics, and test-pattern generation. Incorrect composition can break link bring-up, RX detection, compliance patterns, or power-state transitions.
- Several field groups are counters or split values (`SSC_PEAK`, `SSC_STEP_SIZE`, fractional denominator/quotient/remainder, RTUNE values, LBERT patterns). Consumers must preserve the intended multi-register packing order outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 190504 contain `C20_PHY_CR4_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_PWR_FSM_CFG_0`, which is the first bank of the same coarse-start/coarse-limit family continued here as CFG_1 through CFG_3.
- Lines after 192915 contain the missing `_MASK` definitions for `C20_PHY_CR4_LANE0_DIG_ANA_XF_TX_STAT_EQ_OVRD_0`, beginning with `TX_ANA_POST_MASK` at line 192916.
- The file-level license, include guard, earlier CR4 field groups, later lane-0 TX analog/equalization fields, other lane instances, and final `#endif` are outside this chunk.
- Actual legal values for fields such as PLL multipliers/dividers, SSC parameters, context selectors, P-states, TX rates/widths, DCC controls, RTUNE values, and LBERT modes are not defined here.
- Hardware sequencing for MPLL power-up, recalibration, SRAM bootload, AON supervisor handshakes, TX power-state transitions, DCC calibration, and clock alignment lives in consumer driver code and hardware documentation, not in this macro-only slice.
