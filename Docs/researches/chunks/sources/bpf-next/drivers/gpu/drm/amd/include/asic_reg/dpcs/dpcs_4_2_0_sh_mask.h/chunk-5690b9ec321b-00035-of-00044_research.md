## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.0. It defines C preprocessor constants for register field shifts and masks, almost entirely under `DPCSSYS_CR3_*`, covering lane-level DPCS/DPCSSYS control, analog override, PCS/PMA interface, raw memory, FSM, and IRQ registers. The visible file portion contains no functions, structs, includes, or executable logic: its role is symbolic register layout metadata for other driver code that performs MMIO/register programming.

Important symbols are the repeated `*_SHIFT` and `*_MASK` pairs. Most registers appear 16-bit wide, with masks ending at `0x0000FFFFL` or reserved fields filling unused bits. Major visible groups include:

- TX power/control and DCC DAC fields: `DIG_TX_PWRCTL_*`, `DCC_CR_BANK_*`, `DCC_DAC_*`, TX clock alignment, TX LBERT.
- RX power states and timing: `DIG_RX_PWRCTL_RX_PSTATE_P0/P0S/P1/P2`, `RX_PWRUP_TIME_*`.
- RX VCO/CDR calibration and status: `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `RX_DPLL_FREQ*`.
- RX adaptation/equalization controls and status: `DIG_RX_ADPTCTL_ADPT_CFG_*`, `ATT_STATUS`, `VGA_STATUS`, `CTLE_STATUS`, `DFE_TAP*_STATUS`, slicer and DAC offset controls.
- RX statistics and pattern matching: `DIG_RX_STAT_*` counters, masks, match controls, sample-count controls.
- Analog override/status fields for TX/RX: `DIG_ANA_TX_OVRD_OUT*`, `DIG_ANA_RX_*`, `ANA_TX_*`, `ANA_RX_*`, ATB measurement, calibration, slicer, termination, VCO, EQ, DCC, signal detect.
- Raw PCS/PMA interface registers: `RAWLANEX_DIG_PCS_XF_*`, `RAWLANEX_DIG_PMA_XF_*`, including override inputs/outputs, PCS inputs/outputs, RX adaptation, lane number, ATE overrides, TX/RX termination controls.
- FSM control/status and fast-path calibration flags: `RAWLANEX_DIG_FSM_*`, including jump/override control, status monitor, fast RX/TX calibration flags, lock bits, OCLA, DCC status.
- IRQ status/mask/clear fields: `RAWLANEX_DIG_IRQ_CTL_*`, including RX/TX reset/request/rate/pstate/adaptation, lane mode, PH2 calibration, loopback, and DCC-on-demand IRQs.

Dependencies are implicit: consumers need the matching register-address header for the same ASIC block, plus AMDGPU register access macros that combine address, mask, and shift constants. This file supplies only field encoding information. The naming suggests it integrates with generated AMD display/PHY register programming code, where callers use a mask to preserve unrelated bits and a shift to place field values.

Risks and maintenance concerns:

- This chunk begins mid-definition and ends mid-line, so the complete header boundaries, include guards, and final macro definitions are not visible.
- The constants are hardware ABI: changing a mask or shift can silently misprogram PHY, power, calibration, or IRQ behavior.
- Many fields are reserved; driver code should preserve reserved bits unless hardware documentation explicitly says otherwise.
- Several fields are one-bit override enables paired with override values. Using a value field without its corresponding override enable may have no effect; enabling overrides accidentally can bypass normal PCS/PMA/FSM control.
- Status, IRQ, and clear registers have similar names but different semantics; confusing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` would cause missed or stuck interrupts.
- Because many masks are 16-bit while C constants use `L`, consumers should use appropriately sized unsigned register operations and avoid sign/width assumptions.

Study notes: read these macros as a hardware map, not as logic. For any register, the pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values are encoded as `(value << SHIFT) & MASK`. The visible names expose the lane PHY lifecycle: TX/RX power state selection, VCO/CDR startup and calibration, RX equalization/adaptation, analog measurement/override hooks, FSM fast-calibration shortcuts, PCS/PMA handshakes, and interrupt reporting.
