## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for bit shifts and masks for C20 PHY CR3 lane 3 registers, mostly 16-bit fields. There is no executable logic here; its purpose is to let driver code build, update, and decode packed register values without hardcoding bit positions.

Important symbol families visible:

- `C20_PHY_CR3_LANE3_DIG_ANA_XF_TX_*`: transmit analog override, termination, DCC calibration, equalization override/status, and TX analog control register fields.
- `C20_PHY_CR3_LANE3_DIG_ASIC_RX_*`: ASIC-facing RX input/output fields and override paths for reset, rate, width, VCO load, CDR, signal detect, EQ, DFE taps, IQ, and miscellaneous RX values.
- `C20_PHY_CR3_LANE3_DIG_RX_PWRCTL_*`: RX power-state definitions for `P0`, `P0S`, `P1`, `P2`, power-up timing, RX control, and RX power-state status.
- `C20_PHY_CR3_LANE3_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields, including calibration reset, continuous calibration, frequency tune, counter state, and completion bits.
- `C20_PHY_CR3_LANE3_DIG_RX_CDR_*` / `RX_DPLL_*`: CDR and DPLL frequency control/status masks.
- `C20_PHY_CR3_LANE3_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status for CTLE, VGA, ATT, DFE taps, slicer offsets, DCC offsets, SSM state, and sample/stat counters.
- `C20_PHY_CR3_LANE3_DIG_ANA_XF_RX_*`: RX analog interface overrides/status for power, signal detect, VCO, calibration DACs, AFE overrides, slicer controls, IQC, loopback, termination, and analog control registers.

Dependencies are purely preprocessor-level: consumers need matching register address definitions elsewhere and use these masks/shifts when reading or writing hardware registers. The `__SHIFT` values pair with same-name `*_MASK` values; multi-bit fields require shifting values into position and masking to avoid corrupting neighboring fields.

Integration role: this file is part of AMDGPU display/PHY register access infrastructure. It bridges hardware register layout into C constants used by low-level DCN PHY/link training, power sequencing, calibration, and diagnostics code.

Risks and notable details:

- The chunk starts mid-definition and ends truncated, so this is only a partial view of the header.
- Many fields are override pairs, usually `VALUE` plus `*_OVRD_EN`; setting a value without enabling its override likely has no effect.
- Reserved masks are explicitly defined. Driver writes should preserve or avoid reserved bits unless hardware documentation says otherwise.
- Several fields are self-clearing or have `SELF_CLEAR_DISABLE` bits; polling/ordering bugs are possible if callers treat them like ordinary persistent bits.
- Some names look suspicious or generated from imperfect metadata, e.g. `RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN` inside the `P2` block and `NUN_BIN_STEPS`; these may be hardware database artifacts or typos, but should not be “fixed” manually without source register specs.
- All visible masks are `L` integer constants and mostly 16-bit wide; careless use with wider register helpers should still preserve unrelated upper bits.

Study notes: read this as a hardware map, not hand-authored logic. The key skill is recognizing field groups: TX control/status, RX ASIC interface, power control, calibration, adaptation, statistics, and analog front-end overrides. For debugging, match a failing register access to its macro prefix, then verify whether the code is writing both the value field and the corresponding override/update/self-clear bit.
