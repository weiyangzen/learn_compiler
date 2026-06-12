# Chunk Research: chunk_9ce6a1e83c68_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 23905-26293

## Scope

This chunk is a generated-style AMD DPCS 4.2.0 register shift/mask header segment. It contains only C preprocessor constants: `#define` symbols for bit positions (`__SHIFT`) and bit masks (`_MASK`) grouped under `//DPCSSYS_...` register comments. It defines no functions, structs, enums, variables, includes, conditionals, or executable statements.

The requested range is 2,389 lines. It contains 2,124 `#define` lines and 263 comment lines, including 262 register-group comments and one address-block marker. The range starts in the tail of `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT`, covers the remainder of the `CR0_RAWLANEX` PCS/FSM/IRQ/PMA/TX/RX/ATE field masks, crosses into `// addressBlock: dpcssys_cr1_rdpcstxcrind`, then covers a large `CR1_SUP` supervisor/MPLL/analog/rtune section and ends inside `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1`.

## APIs And Data Defined

The exported API is the macro namespace used by AMD display register helpers. Each register field normally appears as a pair:

- `DPCSSYS_...__FIELD__SHIFT`: least-significant bit index for the field.
- `DPCSSYS_...__FIELD_MASK`: bit mask for the field, usually a 16-bit `0x....L` literal.

These field macros are not register addresses. They are intended to be combined with matching indexed-register offset macros from `dpcs_4_2_0_offset.h`, such as `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_RX_OVRD_IN`, `ixDPCSSYS_CR1_SUP_DIG_REFCLK_OVRD_IN`, and `ixDPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1`.

Major visible API groups:

- `CR0_RAWLANEX` PCS transfer fields: RX override inputs and PCS input mirrors, RX adaptation ACK/FOM, RX-to-TX pre/main/post direction fields, lane number, reserved registers, ATE override controls, RX EQ override controls, termination controls, phase-2 calibration, TX secondary override controls, and RX/TX valid/data/async override fields.
- `CR0_RAWLANEX` FSM/debug fields: FSM override control, memory address/status monitors, fast calibration/adaptation shortcut flags, common-calibration MPLL/RCAL status, fast flag aggregation, CR register/memory lock, TX DCC flags/status, OCLA/debug enables, TX EQ update flag, and RX IQ phase offset.
- `CR0_RAWLANEX` IRQ control fields: RX reset/request/rate/pstate/adapt status, matching clear bits, aggregate IRQ mask fields, lane transceiver-mode IRQ, phase-2 calibration IRQs, serial loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQ status and clear bits.
- `CR0_RAWLANEX` PMA transfer fields: lane/supervisor override inputs and outputs, TX/RX PMA handshakes, RTUNE request/ack, MPHY PWM/data/clock/termination overrides, RX adapt override output, and PMA-side TX/RX request/reset/data-enable loopback controls.
- `CR0_RAWLANEX` TX/RX control fields: TX FSM and clock controls, TX DCC continuous status, TX/RX OCLA fields, RX FSM enable/rate-change behavior, LOS mask timing, RX data-enable override count, off-cancel/adapt continuous status, and UPCS OCLA data/clock enables.
- `CR1_SUP` digital supervisor and clock/MPLL fields: IDCODE low/high data, reference-clock override controls, MPLLA/MPLLB div/HDMI clock override controls, MPLLA/MPLLB override input registers, SSC peak/stepsize pieces, charge-pump controls, supervisor override input/output, prescaler and level overrides, ASIC input mirrors, div/HDMI clock ASIC inputs, bandgap inputs, and charge-pump ASIC inputs.
- `CR1_SUP` analog supervisor/MPLL fields: prescaler control, rtune analog control, bandgap controls, switch power measurement, MPLLA/MPLLB misc/override/ATB/control/reserved registers, including analog test, gearshift, calibration, reset, vreg, CP, divider, bypass, and reserved control fields.
- `CR1_SUP` MPLL power/rtune/analog-output fields: MPLLA/MPLLB power-control override/status/timer/calibration/DAC output, SSC spread type override, clock/reset power-up timers, RTUNE config/status/set/stat/counter fields, analog MPLLA/MPLLB override outputs, analog RTUNE override output, analog status, bandgap override output, and MPLLA/MPLLB PMIX override output.
- `CR1_LANE0` opening lane fields: lane override input and complete TX override input register 0. The chunk then starts TX override input register 1 through `TX_VREGDRV_BYP_OVRD__SHIFT` only.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect and occurs in consumers that include this header with the matching offset header and AMD register-access helpers.

The practical flow encoded by the data is:

- A caller selects a register offset from `dpcs_4_2_0_offset.h`.
- The caller uses one or more `__SHIFT` and `_MASK` macros from this header to pack, clear, extract, poll, or compare a field.
- Register helper code performs the actual indexed register read, write, read/modify/write, polling loop, IRQ clear, or hardware sequencing.

The textual ordering is generated in hardware/register order. Within complete groups, shift definitions generally precede matching mask definitions. This ordering matters only for readability and preprocessing availability, not for runtime execution.

## State And Invariants

The macros are compile-time constants and store no software state. They describe hardware register state and control fields for DPCS CR0 raw-lane transfer logic and CR1 supervisor/lane logic.

Important state categories visible in the field names:

- PCS/PMA handshake state: `REQ`, `ACK`, `RESET`, `PSTATE`, `RATE`, `WIDTH`, `LPD`, `MPLLA/MPLLB` selection/state, data enable, async data, DETRX request/result, clock sync, RX valid, and loopback enables.
- Override state: many fields use value/enable pairs such as `*_OVRD_VAL` with `*_OVRD_EN`, or named control bits plus an override enable. The value bits are meaningful only according to the companion enable and the hardware block being overridden.
- RX calibration/adaptation state: VCO/ref load values, low-frequency VCO selection, AFE/DFE adaptation enables, continuous/off-cancel adaptation, EQ ATT/VGA/CTLE/DFE settings, RX adaptation ACK/FOM, phase-2 calibration request/ack, LOS thresholds, and RX IQ/phase adjustment.
- TX drive/link state: main/pre/post cursor direction or override fields, beacon/async/data enable, TX DCC flags/status, TX clock enable/selection, RX detect allowance by P-state, and secondary TX override fields for serial loopback and data/async data.
- IRQ state: individual status bits, clear bits, and masks are defined separately. Similar names have different hardware side effects depending on whether the register is status, clear, or mask.
- Supervisor/MPLL state: reference clock source/range, bandgap enable and fast-start controls, MPLLA/MPLLB enable/reset/calibration/standby/gearshift/divider/feedback clocks, SSC peak/stepsize, fractional/update controls, charge-pump settings, lock/status bits, power-up and stable timers, and analog DAC outputs.
- RTUNE and analog state: RTUNE request/ack/calibration controls, RX/TX set and status values, timing counters, analog comparator status, bandgap/reference-vreg controls, PMIX selection, analog test bus selection, voltage regulator, PLL bypass, divider, and reserved analog fields.

Visible invariants:

- Most registers are 16-bit CR-style fields, with reserved masks filling unused high bits.
- Shift and mask pairs must remain numerically consistent; common helpers depend on the shift being the low bit of the corresponding mask.
- The `CR1_SUP` MPLLA and MPLLB sections intentionally duplicate many field layouts with only the A/B prefix changed.
- `RESERVED_*`, `RESERVED`, and `NC*` fields are part of the generated layout and should be preserved by read/modify/write code rather than treated as feature bits.
- Exact spelling is part of the API. Field names include generated lowercase names such as `data` and analog names such as `pscaler_atb_select`; consumers must use the generated tokens as-is.

## Dependencies

Direct dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h` supplies the matching indexed register addresses. This chunk only supplies field layout.
- AMD display/DPCS register helper macros outside this file rely on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention for token concatenation and field operations.
- Hardware register specifications or the generated register database define reset values, valid encoded values, side effects, and timing requirements; those are not present in this header.

Adjacent/generated dependencies:

- Earlier lines define the beginning of `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT` and preceding TX PCS/override groups.
- Later lines finish `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1` and continue through the remaining CR1 lane0/lane sections.
- Neighboring DPCS IP-version headers, such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and older `dpcs_3_1_4_sh_mask.h`, likely contain homologous generated fields useful for version comparison but are not direct dependencies.

## Risks

- Manual changes are high risk. A wrong mask or shift compiles cleanly but can program unrelated PHY, PLL, calibration, or interrupt bits.
- The chunk starts and ends mid-register. Local review cannot validate complete field coverage for `TX_PCS_OUT` at the start or `CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1` at the end.
- Repeated A/B MPLL and override layouts are easy to mix up. Token prefixes such as `MPLLA`, `MPLLB`, `CR0_RAWLANEX`, `CR1_SUP`, and `CR1_LANE0` must remain exact.
- IRQ status, IRQ clear, and IRQ mask registers use similar field names but have different side effects in hardware; confusing them in users can drop events or leave interrupts asserted.
- Value/enable override pairs are common. Programming only the value or only the enable may be intentional, but accidental partial updates can leave hardware-generated signals active or force stale software values.
- Reserved fields are explicitly named and masked. Writing non-reset values into reserved ranges risks undocumented hardware behavior.
- Analog/MPLL/RTUNE fields directly affect clock generation, power sequencing, link bring-up, RX detection, signal integrity, and calibration. The header provides layout only, not safe programming recipes.
- Literal formatting should not be used as a semantic signal. Most masks use 16-bit `0x0000....L` formatting, but tooling should compare numeric values and macro names rather than spacing or literal width.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_PCS_OUT` begins before line 23905. This chunk includes `RESERVED_15_1__SHIFT`, `ACK_MASK`, and `RESERVED_15_1_MASK`, but the register comment and `ACK__SHIFT` are outside the requested range.
- Preceding `CR0_RAWLANEX` TX PCS and TX override groups are outside this chunk, so the RX/PCS material here cannot by itself describe the full TX/RX transfer interface.
- `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1` continues after line 26293. This chunk includes shifts through `TX_VREGDRV_BYP_OVRD__SHIFT`; remaining shifts and all masks for this register are in the following chunk.
- The report cannot determine which fields are actively used by driver code, which are generated but unused, or which require special write ordering. That requires consumer-code analysis plus the matching offset header and hardware documentation.
- Reset values, valid enumerations for multi-bit fields, lock/poll timeouts, and side-effect rules are not encoded in this `sh_mask` chunk and must be resolved from adjacent documentation or runtime users.
