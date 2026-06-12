# Chunk Research: chunk_34fa13b0a85a_0062

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 149123-151541

## Scope

This chunk is a data-only slice of the generated DCN 3.2.0 shift/mask register-field header. It contains C preprocessor `#define` constants for bit positions and bit masks in `C20_PHY_CR2` PHY registers. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The range starts in the middle of `C20_PHY_CR2_RAWLANEAON3_DIG_RX_CAL_DONE_BANK_0`: the first visible line is `CAL_HALF_DONE__SHIFT`, while `CAL_FULL_DONE__SHIFT` and the register comment are just before the requested range. It ends cleanly after `C20_PHY_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_2` and before `ADPT_CFG_3`.

The visible groups cover two major PHY naming regions:

- `C20_PHY_CR2_RAWLANEAON3_DIG_RX_*`: raw lane always-on RX DCC/IQ calibration, adaptive equalization status, DFE tap offsets, TX-derived adaptation thresholds, adaptation control registers, CDR detector/recovery controls, signal-detect filtering, override/input/output fields.
- `C20_PHY_CR2_LANEX_DIG_*`: per-lane digital ASIC, TX power/control/status, TX DCC/stat/clock-align/LBERT/FIFO, analog TX override/status/CREG fields, RX ASIC override/status fields, RX power/VCO/CDR/LBERT/DPLL, and the beginning of RX adaptation-control configuration.

Within the requested lines there are 270 register-comment anchors and 2,149 macro definitions: 1,074 `__SHIFT` macros and 1,075 `_MASK` macros. The one-count difference is caused by the chunk beginning after one shift macro for the partially visible `CAL_DONE_BANK_0` register.

## APIs And Data Defined

The public API surface is the generated macro namespace. Each register field is represented by one or both of:

- `C20_PHY_CR2_...__FIELD__SHIFT`, giving the field's least-significant bit position.
- `C20_PHY_CR2_...__FIELD_MASK`, giving the field's bit mask, normally a 16-bit value with an `L` suffix.

Visible raw-lane RX calibration and adaptation definitions include:

- DCC calibration banks 1-3 for control range, full/half data, bypass, phase, IQ calibration, and completion bits. Bank 0 appears only for the tail of `CAL_DONE_BANK_0`.
- Current selected/calculated DCC and IQ fields such as `RX_RECAL_BANK_SEL`, `RX_DCC_CTRL_RANGE`, `RX_DCC_*_CM_CODE`, `RX_DCC_*_DIFF_CODE`, `HALF_RATE`, `FULL_RATE`, and `RX_CAL_DONE`.
- Adapted receiver values for banks 0 and 1: attenuation, VGA, CTLE, DFE taps 1-5, DFE tap-1 offset subfields, valid bits, IQ, reference error, and adaptation done bits.
- Adaptation control registers `ADPT_CTL_0` through `ADPT_CTL_28`, including controls for pattern generation, CTLE/VGA/DFE enables and thresholds, lock/saturation behavior, CDR gating, counters, fine-grain adaptation options, and miscellaneous test/debug fields.
- RX CDR, signal-detect, override, PMA override, input, and output fields.

Visible `LANEX` definitions include:

- ASIC lane/TX/RX override and status fields, including loopback controls, transceiver mode overrides, TX and RX ASIC override inputs, ASIC inputs, ASIC outputs, and override-misc fields.
- TX power-state fields for P0/P0S/P1/P2, TX power-up timers, TX control/status, DCC offset/status, statistic counters, clock alignment status, LBERT pattern generation, level calculation, and FIFO control.
- Analog TX interface fields for TX override outputs, termination-code overrides, analog DCC enable/config/calibration controls, TX equalization overrides/status, analog status outputs/inputs, and analog CREG override fields.
- RX power-state fields for P0/P0S/P1/P2, RX power-up timers, RX control/status, VCO calibration controls/timing/status, RX LBERT control/error, CDR controls/status, DPLL frequency/bounds, and `ADPTCTL_ADPT_CFG_0` through `ADPT_CFG_2`.

Most masks are 16-bit register-field masks. Common shapes include single-bit booleans such as `0x0001L`, split byte fields such as `0x00FFL`/`0xFF00L`, low-nibble/high-nibble fields such as `0x000FL`/`0x00F0L`, and full-register masks such as `0xFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence driver control flow indirectly through the code that includes this header and uses token-pasted field names in register read/modify/write helpers.

The typical consuming flow is:

1. DCN 3.2.0 display or PHY code includes this generated `*_sh_mask.h` header with the matching offset/header definitions.
2. A register programming helper identifies a field by name and uses the `__SHIFT` and `_MASK` macros to pack, update, or extract a value.
3. MMIO helpers combine the field masks with a register address from the matching offset header.
4. The hardware state machine observes the resulting field changes in calibration, adaptation, power-state, override, test, or status registers.

Because all logic is in consumers, a bad value here does not create a C branch locally; it changes which bits consumers write, poll, or decode.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state layout.

State affected by consumers includes:

- RX DCC/IQ calibration banks, selected recalibration bank, current DCC code values, and calibration done bits.
- Adaptive RX equalization state: ATT, VGA, CTLE, DFE tap values, DFE offset validity, IQ/ref-error readings, adaptation-done flags, and adaptation-control policy.
- PHY lane override state for loopback, transceiver mode, TX/RX override enables, PMA output overrides, signal detect, and CDR control.
- TX power sequencing, clocks, reset/data enables, DCC calibration, TX statistics, clock alignment, LBERT pattern generation, FIFO controls, analog TX DCC/equalization/status, and CREG overrides.
- RX power sequencing, VCO calibration, CDR/DPLL configuration, LBERT counters, and initial RX adaptation-control configuration.

Many fields are status or readback masks, but the header does not encode access type. Whether a field is read-only, write-only, self-clearing, or read/write must be inferred from hardware documentation or from the code using the macro.

## Dependencies

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, which supplies register offsets; this chunk supplies only field positions and masks.
- The macro names must match register-field token-pasting helpers used by AMD display code. Consumers typically expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling.
- The constants are part of the AMD DCN 3.2.0 ASIC register contract. They depend on the generated register database for the `C20_PHY_CR2` PHY block rather than on logic elsewhere in this file.
- Hardware-level meaning depends on the PHY/DisplayPort/USB-C lane control implementation using these registers; this chunk alone does not show the caller paths or access ordering.
- Neighboring `dcn_3_2_0_sh_mask.h` chunks define adjacent fields for the same register space, including the omitted start of `CAL_DONE_BANK_0` before this range and the continuation after `ADPT_CFG_2`.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A wrong shift or mask can silently write the wrong bitfield in PHY calibration, power, CDR, DPLL, or override registers.
- Shift and mask pairs must remain consistent: each mask should cover the width implied by its field and begin at the corresponding shift.
- The generated naming convention is part of the API. Renaming fields, changing double-underscore separators, or changing suffixes can break token-pasting consumers even when the numeric values are unchanged.
- Reserved fields such as `RESERVED_15_2`, `RESERVED_15_8`, and similar masks are visible throughout the chunk. Consumers must avoid treating reserved masks as ordinary programmable knobs unless existing hardware sequences require preserving or explicitly setting them.
- Repeated banked/register families are intentionally regular. Copy/paste or generator errors in bank numbers, P-state suffixes, override-enable pairing, or byte-lane masks would compile but program the wrong hardware state.
- The requested range is not a standalone semantic unit: it starts after one macro belonging to `CAL_DONE_BANK_0`. Any chunk-local completeness check must account for that cross-boundary partial register.
- Access type is not represented. A field named like a status bit, done bit, FSM state, or override enable may require different read/write semantics in real code.

## Unresolved Cross-Chunk References

- `C20_PHY_CR2_RAWLANEAON3_DIG_RX_CAL_DONE_BANK_0__CAL_FULL_DONE__SHIFT` and the `CAL_DONE_BANK_0` register comment are immediately before line 149123, so the first visible register is incomplete in this chunk.
- `C20_PHY_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_3` and later RX adaptation-control fields begin after line 151541 and are needed to understand the full ADPTCTL configuration block.
- Register offsets and base-address selection are outside this chunk in the matching DCN 3.2.0 offset/base headers.
- The actual programming sequences, polling loops, and access restrictions for these fields are outside this generated header in AMD display/PHY source files.
- The authoritative generator inputs or hardware register database are not visible here, so field intent beyond names, shifts, and masks remains external.
