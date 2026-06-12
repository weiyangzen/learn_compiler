# Chunk Research: chunk_5c5696d48a25_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 50068-52443

## Scope

This chunk is a generated-style AMD DPCS 4.2.0 register bitfield header slice. It contains only C preprocessor `#define` constants for register field shifts and masks; it declares no functions, types, storage, or executable code. The exposed API is the macro namespace used by AMDGPU/DRM register access code to pack and unpack hardware MMIO fields.

The line range covers 2,376 physical lines, including 2,132 `#define` entries and 244 visible register-comment blocks. It begins inside the `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8` mask definitions, continues through lane-2 RX/adaptation/statistics/analog fields, covers lane-3 ASIC/TX/statistics/TX analog fields, and ends in common CR2 `RAWCMN` MPLL/RTUNE fields.

## APIs And Register Families

- Lane 2 RX adaptation control:
  - The opening lines are the tail of `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`, exposing DFE1-DFE5 adaptation-step masks without the corresponding shifts in this chunk.
  - `ADPT_CFG_9` defines initial error-slicer values for even/odd paths: `ERR_SLE_ADPT_INIT` and `ERR_SLO_ADPT_INIT`.
  - `RST_ADPT_CFG` provides reset bits for ATT, VGA, CTLE boost/pole, and TAP1 adaptation.
  - Status registers expose adapted codes and completion flags for ATT, VGA, CTLE boost/pole, and DFE taps 1-5.
  - Offset/control registers cover DFE data and error VDAC offsets, even/odd RX slicer controls, error slicer level, `RESET_ASM1`, DAC-control selection, and adaptation CR bank address/data fields.
- Lane 2 RX statistic/sample engine:
  - `RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0-5`, `STAT_CTL0-2`, `SMPL_CNT1`, and `STAT_CNT_0-6` define sample-count loading, CR1A/CR1B pattern matching, data masks, correlation/statistic source selection, sample pause/clock/valid-loss control, and statistic counters.
  - `CAL_COMP_CLK_CTL` provides precharge/reference-divider timing fields, and `STAT_STOP` provides a sample-counter stop bit.
- Lane 2 digital-to-analog control and status:
  - `MPHY_RX_PWM_CTL`, `MPHY_RX_TERM_LS_CTL`, and `MPHY_RX_ANA_PWM_CLK_STABLE_CNT` define PWM mode, RX termination low-speed control, and PWM clock-stability count fields.
  - `DIG_ANA_TX_*` blocks expose digital override outputs for TX clock/data/refgen/VCM/serial/reset, MPLLA/MPLLB clock selection, data rate, TX detect, TX term code/clock update, TX equalization leg pull enables/directions, pre/post/main cursor controls, DCC calibration range/control/clock compensation, fast start, loopback clock, and ACJTAG.
  - `DIG_ANA_RX_*` blocks expose RX data rate, word clock, DFE/adaptation enable, AFE/clock/CDR/deserializer power, VCO startup/frequency tune/counter, RX calibration mux/comp/slicer settings, calibration DAC control, IQ phase adjustment, signal-change strobes, RX term code/clock, MPHY PWM/squelch overrides, signal-detect thresholds/calibration, and analog status readback.
- Lane 2 direct analog TX/RX registers:
  - `LANE2_ANA_TX_*` blocks define lower-level analog override and measurement fields for TX clock shift, VCM hold, pull-up/down, power/loopback/refgen/clock/data/serial enables, alternate bus/JTAG, ATB measurement muxes, DCC DAC and DCC control, term code/update/reset overrides, MPLL/word-clock overrides, vref selection, TX peaking/slew/vreg controls, and reserved scratch-style `NC*` fields.
  - `LANE2_ANA_RX_*` blocks define CDR/VCO startup and clock enable controls, IQ phase adjustment, loopback clock, word clock/deserializer fields, slicer controls, AFE/DFE/deserializer/loopback/fast-start power controls, squelch response/threshold, calibration mux and DFE tap enable fields, regref and ATB measurement controls, forced ATB calibration reference, and reserved fields.
- Lane 3 digital ASIC interface:
  - `LANE3_DIG_ASIC_*` blocks define lane loopback, ACJTAG, TX request/pstate/rate/width/MPLLB/data overrides, beacon/disable/enable/nyquist and cursor fields, pre/post cursor, HDMI mode enable, clock-ready/detect-RX/invert/LPD/DC-coupled/FIFO/MPHY/reset overrides, TX/RX ACK/status override outputs, direct ASIC input/output mirrors, and master-lane/repeater/digital-clock/shift synchronization controls.
- Lane 3 TX power, DCC, alignment, LBERT, statistics, and TX analog:
  - `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2` define per-power-state TX analog refgen, VCM hold, clock, word clock, reset, serial, digital clock, data, RX detect, vboost, and DCC calibration enable fields.
  - `TX_PWRCTL_TX_PWRUP_TIME_0-5` define staged power-up timing for refgen, clock, VCM hold, vboost disable, ground-sense hold, RX detect, reset, serial enable, and fast RX detect.
  - `DCC_CR_BANK_ADDR/DATA`, `DCC_DAC_CTRL/RANGE/SEL/ACK/ADDR` expose lane-3 DCC DAC programming and handshake fields.
  - `TX_CLK_ALIGN_TX_CTL_0` defines 16b/20b shift counts and FIFO bypass; `TX_LBERT_CTL` defines LBERT mode, error trigger, and pattern field.
  - Lane-3 `RX_STAT_*` blocks mirror the lane-2 statistic/sample engine.
  - Lane-3 `DIG_ANA_TX_*` and `LANE3_ANA_TX_*` blocks mirror the TX-side digital analog and direct analog TX fields seen for lane 2, but this chunk does not include lane-3 direct analog RX blocks.
- Common CR2 RAWCMN digital registers:
  - `RAWCMN_DIG_CMN_CTL` exposes `PHY_FUNC_RST`.
  - `MPLLA_*` and `MPLLB_*` override blocks define word-div2, TX clock divider, div10/div8 clock enable, bandwidth override, SSC range/clock-select/enable, and fractional-N override fields.
  - `LANE_FSM_OP_XTND`, `CMN_CTL_1`, and `MPLL_STATE_CTL` expose lane FSM extension data, MPLL init-cal disable, RTUNE request, HDMI mode, TX PWM clock overrides, MPLL off/force-on timing, MPLLA/MPLLB state, and bank select.
  - `TX_CAL_CODE`, `SRAM_INIT_DONE`, `OCLA`, `SUP_ANA_OVRD`, `PCS_RAW_ID_CODE`, and `FW_ID_CODE_1/2` provide calibration, SRAM initialization status, OCLA probe controls, supply analog overrides, and ID-code fields.
  - `AON_CMN_RTUNE_RX_VAL_0-7`, `AON_CMN_RTUNE_TXDN_VAL_0-7`, and `AON_CMN_RTUNE_TXUP_VAL_0-7` expose always-on common RTUNE readback values for RX, TX pull-down, and TX pull-up legs. The chunk ends at `RTUNE_TXUP_VAL_7`.

## Control Flow

There is no runtime control flow in this chunk. Its effective flow is compile-time macro substitution: C code includes this header, then register helpers combine `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants to insert or extract bitfields from hardware register values.

The ordering is hardware-map order rather than algorithmic order. Within each register block, shift macros precede mask macros. Across the chunk, the register sequence moves from a partial lane-2 RX adaptation block into lane-2 RX/stat/analog controls, then lane-3 digital TX/stat/TX analog controls, then common RAWCMN digital controls.

## State Model

The chunk does not own software state. It names hardware state fields:

- Adaptive receiver equalization state: ATT/VGA/CTLE/DFE reset bits, adapted tap/code status, adaptation completion flags, slicer levels, and VDAC offsets.
- RX measurement state: sample load/start/stop state, pattern matching masks, statistic counters, correlation/source selection, and valid-loss/sample-count control.
- Lane analog state: TX and RX clock enables, refgen/VCM/reset/serial/data controls, term-code controls, TX equalization controls, DCC calibration controls, RX AFE/CDR/VCO/deserializer/slicer/calibration controls, ATB measurement selections, and signal-detect/squelch fields.
- ASIC interface state: lane loopback, TX request/pstate/rate/width, data enable, cursor settings, HDMI/MPHY modes, power/clock readiness, reset, RX detect, and ACK/status mirrors.
- Common PHY state: PHY reset, MPLLA/MPLLB clocking and spread-spectrum overrides, lane FSM extension, MPLL state/timing, SRAM initialization, calibration/ID readback, supply analog overrides, and RTUNE readbacks.

The macros encode bit layout only. Access direction, reset values, timing requirements, sticky behavior, and write-one-clear semantics are not represented here and must come from the hardware specification or consumer code.

## Dependencies

- This file depends on consumers also including the corresponding DPCS 4.2.0 register address/offset definitions; this chunk contains masks and shifts but no register addresses.
- The macro naming convention is the AMD generated register style: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumer helper code likely relies on exact spelling and paired field names.
- Lane-specific blocks depend on external lane instance mapping. The chunk names lane 2 and lane 3 fields but does not define how software chooses the base address, lane index, or broadcast behavior.
- Common `RAWCMN` fields are shared across lanes and likely interact with lane-local TX/RX controls. Correct programming depends on sequencing outside this header, especially for MPLL state, init-cal disable, RTUNE request, PWM clock selection, and PHY reset.
- Hardware interpretation is external. For example, `*_OVRD_EN` fields usually gate companion `*_OVRD_VAL` fields, `*_SELF_CLEAR_DISABLE` fields affect strobe lifetime, and `*_ACK`/`*_DONE` fields are status/handshake bits, but this header does not enforce those relationships.

## Risks

- Incorrect shifts or masks compile cleanly but can corrupt MMIO programming. Dense packed registers such as lane-3 ASIC TX overrides, lane-2/3 statistic controls, TX equalization, DCC controls, and RAWCMN MPLL overrides are especially sensitive.
- The chunk is visually repetitive across lanes. Lane-2 and lane-3 blocks are similar but not identical: lane 2 includes RX adaptation and direct analog RX blocks, while the visible lane-3 portion emphasizes ASIC/TX controls and omits direct analog RX. Mechanical consumers should not assume perfect symmetry from this slice alone.
- Boundary truncation is significant. The start lacks the `ADPT_CFG_8` comment and shift definitions, while the end stops immediately before later RAWCMN SRAM/power-gating blocks. A merged file report must recover those adjacent contexts.
- Reserved and `NC*` fields are exposed as masks. Writing them casually could alter undocumented hardware behavior; consumers should preserve reserved bits unless the generated register programming model explicitly says otherwise.
- Multiple fields are handshakes or strobes (`*_REQ`, `*_ACK`, `*_DONE`, `*_START`, `*_STOP`, `*_SELF_CLEAR_DISABLE`, update clocks). The header gives names but not polling, timeout, or ordering requirements.
- Lowercase field names in direct analog blocks, such as `ovrd_clk_shift` or `term_code_reg_70`, coexist with uppercase generated fields. Tooling that assumes uniform uppercase field tokens may miss or mishandle those macros.

## Unresolved Cross-Chunk References

- The preceding chunk should contain the beginning of `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`, including its register comment and `DFE1_MU` through reserved shift definitions.
- Earlier chunks likely contain lane-2 RX adaptation configuration registers `ADPT_CFG_0-7` and possibly lane-2 ASIC/TX power-control fields that pair with the lane-2 analog and RX adaptation blocks visible here.
- Adjacent lane-3 chunks are needed to determine whether lane-3 has RX adaptation/direct analog RX blocks analogous to lane 2, or whether those were emitted before/after this slice.
- The next chunk should continue after `DPCSSYS_CR2_RAWCMN_DIG_AON_CMN_RTUNE_TXUP_VAL_7` with `RAWCMN` SRAM built-in logic, power-gating override, or additional common control/status fields.
- The file-level synthesis must reconcile these masks with the companion address header and with driver call sites to distinguish actively programmed fields from generated-but-unused register definitions.
