## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 4.2.2. It defines `#define` constants for register field shifts and masks, mostly 16-bit register layouts, using the naming pattern:

`DPCSSYS_CR4_LANE<N>_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`  
`DPCSSYS_CR4_LANE<N>_<BLOCK>_<REGISTER>__<FIELD>_MASK`

The visible chunk starts in the middle of a definition and ends mid-symbol, so this is only a partial view.

Important covered areas include lane 0 tail definitions and a large lane 1 register block. Lane 0 content shown includes RX statistic counters, sample counters, match controls, analog TX override/status, TX equalization override, DCC DAC override, TX power/measurement/ATB/term-code controls. Lane 1 then mirrors and expands this with ASIC override inputs/outputs, TX/RX power control, VCO calibration, CDR controls, RX adaptation, analog TX/RX controls, signal detect, MPHY/PWM controls, and status fields.

Key symbol groups visible:

- `DPCSSYS_CR4_LANE0_DIG_RX_STAT_*`: sample/stat counter enable, count, pattern match, clock/control, stop bits.
- `DPCSSYS_CR4_LANE0_DIG_ANA_TX_*` and `DPCSSYS_CR4_LANE0_ANA_TX_*`: analog TX override, termination, equalization, DCC, power, measurement, ATB, misc controls.
- `DPCSSYS_CR4_LANE1_DIG_ASIC_*`: lane/ASIC TX/RX override and raw ASIC signal views.
- `DPCSSYS_CR4_LANE1_DIG_TX_PWRCTL_*`: TX p-state enable masks, power-up timing, DCC DAC bank/address/data/control fields.
- `DPCSSYS_CR4_LANE1_DIG_RX_PWRCTL_*`: RX p-state and power-up timing controls.
- `DPCSSYS_CR4_LANE1_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields.
- `DPCSSYS_CR4_LANE1_DIG_RX_CDR_*`: clock-data recovery controls, spread-spectrum counters, gain override, DPLL frequency bounds.
- `DPCSSYS_CR4_LANE1_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status for CTLE, VGA, ATT, DFE taps, slicer/DAC offsets, resets, and CR bank access.
- `DPCSSYS_CR4_LANE1_DIG_ANA_RX_*`: analog RX power/control/VCO/calibration/AFE/scope/slicer/IQ/term/sigdet/MPHY override fields.

Dependencies are purely preprocessor-level. No types, functions, includes, or build logic are visible in this chunk. Consumers are expected to include this header and use the masks/shifts with MMIO/register access helpers defined elsewhere.

Integration role: this file provides ABI-like hardware register layout constants for AMD DRM driver code. Correctness matters because these constants encode hardware bit positions. The consistent `_SHIFT`/`_MASK` pairs allow call sites to compose or decode register values without hard-coded literals.

Risks and maintenance notes:

- The file is likely machine-generated or vendor-derived; manual edits are risky.
- Many fields are lane-specific duplicates. Copy/paste or generation errors could silently affect only one lane.
- Several fields are reserved or `NC*`; driver code should avoid relying on reserved bits unless hardware documentation explicitly requires it.
- Most masks are 16-bit (`0x0000....L`), but callers may operate in wider register types; masking and shifting should preserve intended width.
- The chunk boundary cuts off content, so completeness, include guards, provenance comments, and later lane definitions are not visible here.

Study notes: treat this header as a hardware schema, not executable logic. When tracing behavior, search for the register base names without `__SHIFT`/`_MASK`, then inspect how callers combine these constants with read/modify/write helpers. For lane-related bugs, compare corresponding lane 0/lane 1 field names and masks carefully.
