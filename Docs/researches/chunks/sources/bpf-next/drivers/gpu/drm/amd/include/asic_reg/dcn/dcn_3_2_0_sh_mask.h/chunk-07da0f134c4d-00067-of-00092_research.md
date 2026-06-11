## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style hardware register field header for AMD DCN 3.2.0 PHY register programming. It defines `#define` constants for bit shifts and masks, mostly 16-bit register fields, under the `C20_PHY_CR3_*` namespace. The visible range covers the end of `LANE0` RX analog/cali­bration fields and a large portion of `LANE1` TX/RX control, status, calibration, DPLL/CDR, LBERT, and adaptation registers.

Important symbol patterns:

- Each register field has paired `__SHIFT` and `_MASK` constants, e.g. `C20_PHY_CR3_LANE1_DIG_ASIC_TX_OVRD_IN_0__RESET_OVRD_EN__SHIFT` and `..._MASK`.
- `LANE0` visible symbols focus on RX analog transfer/control: `RX_ANA_*`, IQ calibration, signal detect calibration, VCO override, DAC/calibration, AFE override, status in/out, and analog control registers `RX_ANA_CREG00` through `RX_ANA_CREG11`.
- `LANE1` visible symbols cover ASIC-facing TX/RX override and live input/output mirrors: `DIG_ASIC_TX_OVRD_IN_*`, `DIG_ASIC_TX_ASIC_IN_*`, `DIG_ASIC_RX_OVRD_IN_*`, `DIG_ASIC_RX_ASIC_IN_*`, and corresponding status/output macros.
- Power-state programming is explicit for TX and RX: `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2`, `RX_PWRCTL_RX_PSTATE_P0/P0S/P1/P2`, plus power-up timing registers.
- Calibration/control areas include TX/RX DCC, TX clock alignment, TX/RX LBERT, RX VCO calibration, RX CDR/DPLL, and the beginning of RX adaptation config.

Dependencies are purely preprocessor-level in this chunk. The header provides constants consumed by register access code elsewhere, likely through common AMD GPU bitfield helpers. No functions, types, includes, or executable logic are visible here.

Integration role: this file acts as an ABI-like contract between driver code and DCN 3.2.0 display PHY hardware. Callers use these masks/shifts to compose MMIO/register values without hardcoding bit positions. The `LANE1` repetition mirrors `LANE0` naming, suggesting per-lane register programming tables or lane-specific accessors elsewhere.

Risks and gotchas:

- A single incorrect mask or shift can silently program the wrong hardware bit; there is no type checking.
- Many fields have paired override value and override enable bits. Setting a value without the matching `*_OVRD_EN` bit may have no effect; setting enable bits accidentally can force hardware out of normal control.
- Several fields are marked `RESERVED_*`; writes should preserve existing values unless hardware documentation says otherwise.
- The chunk begins mid-definition and ends mid-register group, so file guards, generation source, and full lane coverage are not visible.
- There is a visible naming anomaly in `C20_PHY_CR3_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN`, which may be intentional silicon naming or a generated typo; consumers should verify before relying on semantic naming.

Study notes: read these macros as register documentation encoded for C. The useful mental model is `value = (field << SHIFT) & MASK`, with reserved bits preserved. Focus on groups: ASIC override registers describe software-forced inputs/outputs, power-control registers describe state-machine sequencing, status registers expose hardware state, and calibration blocks tune signal integrity paths such as DCC, VCO/CDR, EQ, IQC, and LBERT.
