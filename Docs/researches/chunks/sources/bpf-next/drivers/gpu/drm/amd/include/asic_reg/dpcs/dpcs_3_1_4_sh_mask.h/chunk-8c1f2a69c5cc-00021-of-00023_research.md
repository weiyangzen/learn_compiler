## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD DPCS/DCIO hardware, likely consumed by AMDGPU display/link code when programming ASIC register fields. It contains no functions or types, only `#define` constants pairing each register field with `__SHIFT` and `__MASK` values.

Important visible register groups include CR2 lane digital TX/RX controls, RX power states, VCO/CDR calibration and status, RX adaptation controls, analog TX/RX override/status controls, PCS/PMA cross-interface override registers, FSM controls/status, IRQ status/clear/mask registers, and a later `addressBlock: dpcssys_dcio_dcio_dispdec` section with DCIO/UNIPHY/display decoder fields. Naming is structured as:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Most CR2 lane registers are 16-bit masks ending in `L`, while the DCIO/display decoder block uses wider 32-bit masks such as `0x0F000000L`.

Key visible configuration surfaces:

- RX power-state definitions for `P0`, `P0S`, `P1`, and `P2`, controlling analog AFE, clock regulator, clock enable, deserializer, CDR, VCO reset/calibration, continuous calibration, and digital clock enable bits.
- RX timing and calibration registers such as `RX_PWRUP_TIME_*`, `RX_VCO_CAL_CTRL_*`, `RX_VCO_CAL_TIME_*`, and `RX_VCO_STAT_*`.
- CDR and DPLL controls/status: `RX_CDR_CDR_CTL_*`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and frequency bounds.
- RX adaptation/equalization controls: `RX_ADPTCTL_ADPT_CFG_*`, threshold/mu settings, CTLE/VGA/DFE enable fields, status registers for ATT/VGA/CTLE/DFE taps, slicer and DAC offset controls.
- Analog override surfaces for TX/RX: `ANA_TX_OVRD_OUT*`, `ANA_TX_EQ_OVRD_OUT_*`, `ANA_RX_CTL_OVRD_OUT`, `ANA_RX_PWR_OVRD_OUT`, `ANA_RX_VCO_OVRD_OUT_*`, `ANA_RX_CAL`, `ANA_RX_SCOPE`, and status registers.
- PCS/PMA interface controls for TX/RX override, reset/request handshakes, rate/width/pstate fields, loopback, data enable override, adaptation requests, ATE override, and term controls.
- FSM control/status bits for fast calibration/adaptation shortcuts, command override, memory/status monitors, lock bits, and common calibration done/init status.
- IRQ fields for RX/TX reset/request/rate/pstate/adaptation/PH2 calibration/loopback/DCC events, with matching clear and mask definitions.
- DCIO/display decoder fields for generic clocks, reference clock output selection, UNIPHY channel inversion/crossbar mapping, pinstraps, intercept state, PWM frame-start display select, genlock/swaplock pad controls, and soft reset bits.

Dependencies are implicit: this header depends on C preprocessor inclusion and on matching register-address headers elsewhere. It does not include any headers in the visible chunk and provides only numeric constants; actual register access must come from surrounding AMDGPU/DC code helpers/macros.

Integration role: this file is ABI/hardware-interface relevant. Driver code can combine a field value with `__SHIFT` and `__MASK` when reading, modifying, or writing memory-mapped ASIC registers. The constants encode the contract between software and the DPCS/DCIO hardware register layout for this ASIC generation.

Risks:

- Any incorrect shift/mask silently programs the wrong hardware bits, especially dangerous for power, reset, clock, CDR/VCO calibration, and IRQ mask/clear fields.
- Reserved fields are explicitly defined in many registers; callers should avoid writing non-reset values unless hardware documentation requires it.
- Many similarly named registers differ only by lane domain, direction, or suffix (`OVRD_IN`, `OVRD_OUT`, `PCS_IN`, `PMA_IN`, ATE variants), so copy/paste errors are plausible.
- This chunk begins and ends mid-file; surrounding include guards, earlier/later register definitions, and any generation metadata are not visible.
- The visible tail is truncated at `#define DCIO_SOFT_RESE`, so the `DCIO_SOFT_RESET` block is incomplete in this chunk.

Study notes: read this as generated hardware metadata, not business logic. Group names reveal the hardware pipeline: lane digital controls, analog PHY controls, PCS/PMA crossing, calibration FSM, IRQ plumbing, then DCIO/UNIPHY display decoder controls. When tracing driver behavior, search for the exact `REGISTER__FIELD_MASK` names to find where AMDGPU programs link bring-up, power sequencing, equalization, calibration, and display output routing.
