# Chunk Research: chunk_d0a1c7d173de_0047

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 112841-115262

## Scope

This chunk is part of a generated AMD DCN 4.1.0 ASIC register shift/mask header. It contains preprocessor constants only: no functions, types, executable statements, includes, or local control-flow constructs. The visible range has 2,152 `#define` entries split into 1,072 `__SHIFT` constants and 1,080 `_MASK` constants, grouped by 270 register comments.

The line range begins inside an existing register block, `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1`, with only its later mask definitions visible. It ends at the comment for `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP`; the shift/mask definitions for that final commented register begin after this chunk.

## API Surface

The public API exported by this chunk is the macro namespace for DCN 4.1.0 DPCSSYS CR2 PHY/register fields. Each register group follows the generated naming convention:

- `DPCSSYS_CR2_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_CR2_<block>_<register>__<field>_MASK`

The constants define bit positions and masks for 16-bit register fields, usually with masks ending in `L`. Consumers are expected to combine these constants with the corresponding register address definitions from sibling generated ASIC register headers and with AMDGPU/DC register access helpers.

Major visible macro families:

- `DPCSSYS_CR2_LANE3_*`: tail of lane 3 digital RX statistics, analog TX override/status, TX DCC, termination, VREG, ATB, and miscellaneous analog TX control fields.
- `DPCSSYS_CR2_RAWCMN_*`: raw common digital controls for PHY reset, MPLLA/MPLLB overrides, SSC controls, lane FSM extension, common control, MPLL state, calibration status, OCLA, always-on common rtune values, SRAM bootloader config, power-gate overrides, supervisor overrides, VREF stats, resource handshakes, reference range override, and miscellaneous common config.
- `DPCSSYS_CR2_RAWLANE0_*`: raw lane 0 PCS/PMA/FSM/IRQ/TX/RX/ATE register fields. This is the largest complete block in the chunk.
- `DPCSSYS_CR2_RAWLANE1_*`: beginning of raw lane 1 PCS and FSM fields, structurally mirroring lane 0 up to the `FAST_RX_PWRUP` boundary.

## Register Groups And State

### Lane 3 Tail

The first lines complete `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1` masks for statistic counter enables, pause/clock controls, data delay selection, valid-loss clear, and valid control. The matching shifts for this register are in the preceding chunk.

The following lane 3 RX statistic groups define sample-count and statistic-counter readback fields:

- `SMPL_CNT1` and `STAT_CNT_0` through `STAT_CNT_6` use 15-bit count fields plus a `SMPL_CNT1_DONE` bit.
- `CAL_COMP_CLK_CTL` controls precharge and reference divider count.
- `MATCH_CTL2` through `MATCH_CTL5` define pattern and pattern-mask slices for CR1A/CR1B bits 19:5.
- `STAT_CTL2` and `STAT_STOP` expose sample/count delay and stop controls.

The lane 3 analog TX groups define override and observation state for transmitter hardware:

- `DIG_ANA_TX_OVRD_OUT`, `DIG_ANA_TX_OVRD_OUT_2`, `ANA_TX_PWR_OVRD`, and `ANA_TX_OVRD_CLK` gate or override clocks, data enable, reset, serial enable, MPLLA/MPLLB clock enable, loopback, fast start, RX detect, and data-rate related control.
- `DIG_ANA_TX_TERM_CODE_*`, `ANA_TX_TERM_CODE`, and `ANA_TX_TERM_CODE_CTRL` split termination-code value, update/reset strobes, override enables, and source selection across multiple registers.
- `DIG_ANA_TX_EQ_OVRD_OUT_0` through `_5` split TX equalization controls across load clock, leg pull enables, mux selection, pre/post controls, and leg pull direction.
- `DIG_ANA_STATUS_0` exposes analog status/acknowledgement bits, including TX clock shift ack, RX detect results, loopback state, RX calibration result, scope data, TX DCC calibration result, and EQ mux status.
- `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_ALT_BUS`, and `ANA_TX_OVRD_MEAS` select analog test bus, measurement, pull-up/down, JTAG, and calibration observation paths.
- `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, `ANA_TX_MISC1`, `ANA_TX_MISC2`, `ANA_TX_SEL_MUX`, `ANA_TX_VREG_CTRL`, and reserved groups expose DCC DAC controls, VREF/rboost/iboost controls, calibration muxing, VREG trim/mode/ring controls, slew/power-gate style bits, and reserved or no-connect fields.

### RAWCMN Common PHY

The `RAWCMN` section defines common digital and always-on PHY control state:

- `DIG_CMN_CTL` exposes `PHY_FUNC_RST`.
- `DIG_MPLLA_OVRD_IN`, `DIG_MPLLB_OVRD_IN`, their bandwidth override value registers, and `SSC_CTL_OVRD_IN_0/1` provide override values/enables for word divide, TX clock divide, div8/div10 clocks, bandwidth, SSC range/clock/enables, and fractional-N controls.
- `DIG_CMN_CTL_1` covers init-cal disable overrides, `RTUNE_REQ`, HDMI mode enable, and TX PWM clock select/enable overrides.
- `DIG_MPLL_STATE_CTL` carries MPLL off-time and A/B state fields; this likely participates in common PLL sequencing.
- `DIG_TX_CAL_CODE`, `DIG_SRAM_INIT_DONE`, `DIG_OCLA`, `DIG_SUP_ANA_OVRD`, ID-code registers, and firmware ID registers expose common calibration/status/debug/identity state.
- `DIG_AON_CMN_RTUNE_RX_VAL_0..7`, `TXDN_VAL_0..7`, and `TXUP_VAL_0..7` expose repeated always-on rtune values. RX values use 6-bit masks; TXDN/TXUP values use 10-bit masks.
- Always-on common control/status groups cover SRAM bootloader start/bypass, PMA/PCS power stability and power enable overrides, monitor valid and analog isolation overrides, supervisor MPLL/refclk force/ack overrides, VREF calibration status, resource request/ack overrides and raw ASIC in/out state, reference-range override, MPLL powerdown time, and external resistor override controls.

### RAWLANE0

The lane 0 block is nearly complete and covers several hardware interfaces:

- `DIG_PCS_XF_TX_*` and `DIG_PCS_XF_RX_*` define PCS-facing TX/RX request, reset, pstate, low-power disable, width, rate, MPLL select/enable, master MPLL state, async/beacon controls, data enable overrides, RX loss threshold, adaptation controls, VCO/ref load values, PCS in/out status, RX adaptation acknowledgement/FOM, lane number, reserved registers, ATE overrides, RX EQ overrides, term-control overrides, and phase-2 calibration fields.
- `DIG_FSM_*` defines FSM override controls, memory address/status monitors, fast-path calibration toggles for RX startup/adapt/AFE/DFE/bypass/reflvl/IQ and continuous calibration/adaptation/data/phase/AFE, common calibration MPLL/RCAL init/done status, fast flags, register/memory locks, TX DCC flags/status, OCLA enables, TX EQ update flag, and RX IQ phase offset.
- `DIG_IRQ_CTL_*` defines single-bit IRQ status and clear registers for RX reset/request/rate/pstate/adapt request/adapt disable, lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback, DCC on-demand, TX reset/request, plus two interrupt mask registers.
- `DIG_PMA_XF_*` defines PMA-facing lane/MPLL override in/out, supervisor state, TX/RX request and reset override outputs, async/beacon/loopback/data-enable controls, PMA in status, lane rtune control, MPHY overrides, and RX adaptation override output.
- `DIG_TX_CTL_*` and `DIG_RX_CTL_*` expose TX/RX FSM, clock, DCC continuous status, OCLA/UPCS OCLA, RX LOS masking, RX data-enable override, off-canonical continuous status, and adaptation continuous status.
- Later ATE and extended PCS groups split RX/TX ATE overrides into additional registers, including RX/TX data enable, term controls, adaptation enable, I/Q and load values, master MPLL loop state, and TX/RX override outputs.

### RAWLANE1 Start

The lane 1 portion mirrors the earlier lane 0 PCS and FSM layout from `DIG_PCS_XF_TX_OVRD_IN` through `DIG_FSM_FAST_TX_RXDET`, then stops at the comment for `DIG_FSM_FAST_RX_PWRUP`. Its visible fields include TX/RX PCS overrides, PCS in/out status, RX adaptation/FOM, TX pre/main/post direction, lane number, reserved registers, ATE overrides, RX EQ override fields, phase-2 calibration, FSM override/status monitors, and fast RX/TX calibration toggles through `FAST_TX_RXDET`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A register comment names a hardware register.
2. One or more `__SHIFT` macros define bit offsets within that register.
3. Matching `_MASK` macros define the corresponding bit masks.

Runtime behavior is imposed by external driver code that uses these constants for register read/modify/write operations. The visible field names imply hardware state-machine and handshake flows for reset/request/ack, calibration init/done, interrupt status/clear/mask, PLL override enable/value pairs, power-gate enable/stable pairs, and ATE/manual override paths, but those flows are not implemented here.

## Dependencies

This header slice depends on the surrounding generated register definition set for meaning:

- Register address macros with the same register names are expected in sibling DCN 4.1.0 ASIC register headers.
- Driver code must pair each mask with its corresponding shift and must preserve reserved bits during writes.
- The macros are plain preprocessor symbols; there is no type safety, range checking, or automatic masking.
- The lane-specific namespaces are patterned. Lane 1 definitions here depend conceptually on the same register schema as lane 0, but the full lane 1 block continues past this chunk.

## Risks And Gotchas

- The chunk starts mid-register. `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1` has visible masks for fields whose shifts are outside this range. A per-file merge must connect those with the preceding chunk.
- The chunk ends at a register comment. `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP` has no visible shift/mask definitions in this chunk; they begin in the following chunk.
- Reserved and no-connect fields are exported like normal fields. External writers should avoid changing reserved bits unless required by hardware documentation.
- Many override registers use value/enable field pairs. Setting an override value without its enable, or leaving an enable asserted after diagnostic use, can change PHY behavior in hard-to-debug ways.
- IRQ status and clear registers are represented by similarly named one-bit fields. Mixing status, clear, and mask macros can cause lost interrupts or stale interrupt state.
- Repeated lane/common patterns create copy/paste risk: lane 0 and lane 1 names are visually similar but target different hardware lanes.
- Several fields control PHY reset, PLL, clock, calibration, power, and analog measurement state. Incorrect writes can affect link bring-up, calibration convergence, power gating, or debug visibility.

## Unresolved Cross-Chunk References

- Preceding chunk: missing `__SHIFT` definitions and earlier masks for `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1`.
- Following chunk: definitions for `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP` and later RAWLANE1 FSM/IRQ/PMA/TX/RX groups.
- External generated headers: register offset/address definitions corresponding to these shift/mask names.
- External driver code: actual register access call sites that define sequencing, polling, locking, and reserved-bit preservation behavior.
