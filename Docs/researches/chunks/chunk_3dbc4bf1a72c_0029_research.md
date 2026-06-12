# Chunk Research: chunk_3dbc4bf1a72c_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 68078-70511

## Scope

This chunk is a generated DPCS 4.2.3 shift/mask header slice for AMD display PHY/control-space registers. It contains only C preprocessor constants and register-name comments. There are no functions, structs, enums, inline helpers, includes, or executable statements in this range.

The chunk starts in the middle of `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT`, covering only its last three mask constants, then continues through lane 3 analog TX/DCC/ATB fields, common raw PHY/PLL/power/tuning fields, all visible raw lane 0 PCS/FSM/IRQ/PMA/TX/RX control fields, and the beginning of the matching raw lane 1 PCS/FSM/IRQ field set. The range ends in the middle of `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR`, after its two shift definitions but before its mask definitions.

Within the requested lines there are 2,144 `#define` lines: 1,111 `__SHIFT` definitions and 1,033 `_MASK` definitions, grouped under 290 visible register comments.

## APIs And Data Defined

- The public API surface is a set of macros named `DPCSSYS_CR3_*__<FIELD>__SHIFT` and `DPCSSYS_CR3_*__<FIELD>_MASK`.
- Shift macros define the low bit position for a field inside an indexed DPCS register. Mask macros define the corresponding bit mask, mostly 16-bit values with an `L` suffix such as `0x0001L`, `0x03FFL`, `0xF800L`, and `0xFFFFL`.
- Register comments identify the register each field group belongs to, for example `DPCSSYS_CR3_LANE3_DIG_ANA_TX_TERM_CODE_OVRD_OUT`, `DPCSSYS_CR3_RAWCMN_DIG_MPLLA_OVRD_IN`, `DPCSSYS_CR3_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`, and `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_IRQ_MASK`.
- These are field-level companions to `ixDPCSSYS_CR3_*` address macros in `dpcs_4_2_3_offset.h`. For example, the visible lane 3 analog TX fields correspond to indexed offsets around `0x13a0-0x13ef`, common raw fields around `0x2000-0x2040`, and raw lane 0 fields starting at `0x3000`.

Major visible register families:

- Lane 3 analog TX digital override/status fields: TX termination code overrides, termination clock override, TX EQ override words, analog status bits, TX DCC DAC override controls, fast-start/clock-loopback override bits, and reserved field masks.
- Lane 3 analog TX direct controls: measurement override, power override, alternate bus selection, ATB measurement controls, DCC DAC/control, termination code/control, override clock, miscellaneous TX configuration, and reserved TX registers.
- Raw common digital PHY controls: common control, MPLLA/MPLLB override and bandwidth fields, SSC override words, lane FSM operation extension, MPLL state control, TX calibration code, SRAM init-done, OCLA, supervisor analog override, PCS/FW ID fields, AON resistor-tune values for RX/TX pull-down/TX pull-up instances 0-7, SRAM bypass-load config, power-gate override in/out, supervisor override, VREF stats, resistor override, ASIC in/out, reference range override, and misc configuration.
- Raw lane 0 PCS transfer fields: TX/RX override inputs and outputs, PCS input/output state, RX adapt acknowledgements and figure-of-merit, TX pre/main/post direction, lane number, ATE overrides, RX EQ delta/IQ override, TX/RX termination control, RX phase-2 calibration, and extra late ATE/master-MPLL fields.
- Raw lane 0 FSM fields: override control, memory address/status monitors, fast calibration/adaptation controls for startup, AFE, DFE, bypass, reference-level, IQ, supervisor, TX common mode/RX detect, RX power-up/VCO waits, continuous calibration/adaptation, fast flags, CR locks, TX DCC flags/status, OCLA, TX EQ update flag, common calibration status, and RX IQ phase offset.
- Raw lane 0 IRQ fields: reset-return request, RX reset/request/rate/pstate/adapt request/adapt disable IRQ status and clear registers, combined RX/lane/DCC IRQ mask, TX IRQ mask, lane transceiver-mode IRQ and clear, RX phase-2 calibration request/disable IRQ and clear, lane RX-to-TX serial loopback IRQ and clear, DCC on-demand IRQ, and TX reset/request IRQ plus clear registers.
- Raw lane 0 PMA/TX/RX control fields: lane override in/out, supervisor PMA override and inputs, TX/RX PMA override/output fields, lane RTUNE, MPHY override in/out, RX adaptation override, TX FSM/clock/DCC/OCLA controls, and RX FSM/loss-of-signal/data-enable/off-cancel/adaptation/OCLA controls.
- Raw lane 1 PCS/FSM/IRQ fields: this chunk repeats the same PCS and FSM field layout visible for raw lane 0 and proceeds through the first part of the raw lane 1 IRQ group.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register-access code and by token-pasting register-table macros.

The implied consuming flow is:

1. `dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
2. Display PHY/DPCS code names an indexed register through an `ixDPCSSYS_CR3_*` offset macro.
3. Field update helpers combine a `__SHIFT` and `_MASK` macro to clear, position, and write a field value.
4. Hardware observes the resulting DPCS indexed-register read or write.

Because the file is macro data, behavioral effects are indirect. A wrong shift or mask can make otherwise correct code update the wrong bits in DPCS lane analog controls, PLL/common controls, PCS/FSM state controls, PMA controls, or IRQ status/mask/clear registers.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes by itself.
- The constants describe bit layout for hardware state in DPCS control registers.
- Consumer writes may affect TX analog enable/reset/data-rate/termination/EQ/DCC behavior, ATB and measurement routing, MPLLA/MPLLB override behavior, SSC controls, common AON tuning, power-gating override state, PCS TX/RX override state, RX adaptation and calibration state, FSM fast-calibration policy, PMA lane state, TX/RX controller state, and interrupt mask/clear/status state.
- Consumer reads may interpret status fields such as analog status, calibration results, SRAM init-done, PCS outputs, FSM status monitors, DCC status, adaptation status, and IRQ status bits.
- Many fields are single-bit control/status flags, but several are multi-bit fields with nontrivial widths, such as TX termination code, EQ pre/post controls, DCC calibration controls, MPLL multiplier/divider/reference-frequency fields, SSC fraction/frequency-spread fields, AON RTUNE values, FSM monitor fields, and IRQ mask aggregates.
- `RESERVED_*` fields are still exposed as masks and shifts. Consumers should preserve them unless an ASIC-specific sequence explicitly requires otherwise.

## Dependencies

- Direct include dependency found in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes the DPCS 4.2.3 offset and shift/mask headers for DCN 3.1.6 resource setup.
- Register addresses for these fields come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which defines the matching `ixDPCSSYS_CR3_*` indexed register offsets.
- Absolute MMIO/indexed-register access also depends on the DPCS base segment definitions in the including resource code, such as `DPCS_BASE__INST0_SEG*`.
- Runtime users depend on AMD display register helpers and generated register-list macros outside this chunk; this file only supplies field geometry.
- Neighbor ASIC variants `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and DCN 4.1.0 generated headers contain closely related field layouts. They can help identify generated-pattern intent, but DPCS 4.2.3 remains the authoritative contract for this include path.

## Risks And Invariants

- The core invariant is exact generated hardware-field fidelity. A one-bit shift or mask error can silently redirect a field update inside a 16-bit indexed PHY register.
- The first three lines belong to a register block that starts before this chunk. Local tools must not infer that `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT` lacks its shift definitions or earlier masks.
- The last register block is incomplete in this chunk. Local tools must not infer that `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR` lacks masks; they are immediately outside the requested range.
- Raw lane 0 and raw lane 1 definitions are intentionally parallel. Copy/paste or regeneration mistakes that mix `RAWLANE0` and `RAWLANE1` names would compile but target the wrong lane field set.
- Several `IRQ_MASK` register names contain the word `MASK` while also defining `__SHIFT` fields. Automated counters should distinguish macro suffix `_MASK` from register names such as `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_IRQ_MASK__RX_REQ_IRQ_MSK__SHIFT`.
- IRQ status and clear registers use near-identical one-bit layouts. Confusing status, clear, and mask register names can leave interrupts uncleared or masked unexpectedly.
- Override-enable fields are paired with value fields throughout the analog, PCS, PMA, and FSM sections. Programming a value field without its corresponding override-enable field may have no effect; setting an override-enable bit with the wrong value field can force unwanted PHY state.
- Reserved masks cover unused bits in many 16-bit registers. Generic write paths must preserve reserved bits unless the hardware sequence explicitly documents a full-register write.
- Mask widths vary between compact 16-bit-looking values in this DPCS 4.2.3 header and wider zero-padded forms in some neighboring generated variants. Formatting differences should not be treated as semantic differences, but numeric values must match the ASIC field width.

## Unresolved Cross-Chunk References

- Lines before 68078 contain the comment, shifts, and earlier masks for `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT`; this chunk only sees `TX_DIV4_EN_MASK`, `TX_RXDET_EN_MASK`, and `TX_OVRD_EN_MASK`.
- Lines after 70511 contain the two masks for `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR`, followed by the rest of raw lane 1 IRQ status/clear fields and later raw lane 1 PMA/TX/RX groups.
- The complete raw lane 1 block must be compared with raw lane 0 outside this chunk to verify that all intended lane-parallel registers are present.
- The offset header gives register addresses, but this chunk alone cannot prove which runtime register sequences use each field or whether a field is read-only, write-one-to-clear, sticky, or write-preserved.
- The generated source database for DPCS 4.2.3 is not present here, so reserved-field intent, reset values, side effects, and hardware timing requirements remain external.
