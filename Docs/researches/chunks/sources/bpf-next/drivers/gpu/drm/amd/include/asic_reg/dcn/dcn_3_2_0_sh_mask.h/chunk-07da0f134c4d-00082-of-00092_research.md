## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated AMD DCN 3.2 register field mask/shift header. It defines C preprocessor constants for 16-bit C20 PHY CR4 register fields, mostly `*_SHIFT` and `*_MASK` pairs. There are no functions, structs, includes, or executable logic visible here.

Important symbol groups visible:

- `C20_PHY_CR4_LANE1_DIG_ANA_XF_RX_*`: lane 1 RX analog interface fields for DAC calibration, AFE trims, slicer controls, IQ bypass/data adjustment, loopback, term codes, status inputs/outputs, and analog control registers `RX_ANA_CREG00` through `RX_ANA_CREG11`.
- `C20_PHY_CR4_LANE2_DIG_ASIC_*`: lane 2 ASIC-facing TX/RX override and status fields, including lane mode, loopback, reset, invert, data enable, request, low-power disable, p-state, rate, width, FIFO, EQ, DFE, VCO, and miscellaneous override controls.
- `C20_PHY_CR4_LANE2_DIG_TX_PWRCTL_*` and `RX_PWRCTL_*`: per-pstate power sequencing controls and timing fields for TX/RX analog and digital enable/reset sequencing.
- `C20_PHY_CR4_LANE2_DIG_TX_DCC_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`: calibration and clock/data recovery control/status bitfields.
- `C20_PHY_CR4_LANE2_DIG_TX_LBERT_*` and `RX_LBERT_*`: loopback/BERT pattern, mode, sync, and error-count fields.
- `C20_PHY_CR4_LANE2_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status fields for CTLE, VGA, attenuation, DFE taps, thresholds, adaptation reset, and FSM status.

Dependencies are implicit: these constants are meant to be consumed by AMDGPU/DCN register access helpers that combine register addresses with `SHIFT`/`MASK` values for MMIO reads/writes. The visible chunk itself depends only on the C preprocessor.

Integration role: this file is part of the hardware contract between the AMD DRM display driver and DCN 3.2 PHY registers. The masks encode which bits are writable/readable for each hardware field; incorrect values can directly affect link training, power sequencing, calibration, equalization, loopback, and display PHY bring-up.

Risks and edge cases:

- Reserved fields are explicitly named and masked; callers must preserve or avoid writing reserved bits.
- Many controls use paired value and override-enable bits, e.g. `*_OVRD_VAL` plus `*_OVRD_EN`; setting only one side may have no effect or force unintended hardware state.
- Several fields are self-clearing or have `SELF_CLEAR_DISABLE` bits, so polling/write sequencing matters.
- The chunk begins and ends mid-file, including a truncated first fragment and final incomplete define, so this is not independently compilable as shown.
- One visible naming inconsistency appears in `C20_PHY_CR4_LANE2_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN_*`, where a P2 register field uses `RX_P0` in the field name; treat generated names as authoritative unless validated against the hardware spec.

Study notes: read each comment block as one hardware register. Within a block, `__FIELD__SHIFT` gives the low bit and `__FIELD_MASK` gives the bit mask. Most masks fit 16 bits and use an `L` suffix. Status registers expose hardware state, while `OVRD`, `CTL`, `PSTATE`, and calibration blocks drive PHY behavior.
