## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield mask header for NBIO 6.1, covering part of the `DWC_E12MP_PHY_X4_NS_X4_3` PCIe/PHY register namespace. It defines C preprocessor constants only: each register field has a `__SHIFT` value and a matching `_MASK` value, mostly for 16-bit PHY registers.

Important symbols are grouped by comment headers naming hardware registers. The visible area covers supervisor analog MPLL/ATB and RTUNE fields, lane 0 digital/analog TX/RX control/status fields, and the start of equivalent lane 1 definitions. Major functional groups include:

- MPLL and analog test bus controls: `SUP_ANA_MPLLA_ATB*`, `SUP_ANA_MPLLB_*`, `SUP_ANA_RTUNE_*`, `SUP_ANA_BG`.
- Digital RTUNE status and set values: `SUP_DIG_RTUNE_*`.
- Lane ASIC override/input/output interfaces: `LANE0_DIG_ASIC_*`, later repeated for `LANE1_DIG_ASIC_*`.
- TX/RX power-state configuration: `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2`, `RX_PWRCTL_RX_PSTATE_P0/P0S/P1/P2`.
- PHY calibration and status: `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`, `RX_ADPTCTL_*`.
- Analog override and measurement controls: `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, `LANE0_ANA_TX_*`, `LANE0_ANA_RX_*`.

The dependency model is header-only and macro-based. Consumers are expected to include this file together with address-definition headers and use masks/shifts when composing or decoding MMIO/indirect register values. No functions, structs, enums, includes, or conditional compilation are visible in this chunk.

Integration-wise, this file is ABI/binary-tooling relevant because the constants encode hardware register layouts. Driver code that programs NBIO/PHY state likely depends on exact numeric masks for power sequencing, link training, RX/TX equalization, VCO/CDR calibration, loopback, LBERT testing, and analog diagnostics. The repeated lane pattern suggests generated per-lane register definitions where lane 1 mirrors lane 0 with renamed prefixes.

Risks and gotchas:

- The chunk begins mid-token (`e DWC_E12MP...`) and ends mid-definition, so this is not a complete source view.
- Most masks are 16-bit values with `L` suffixes; callers must avoid writing reserved bits unless the surrounding driver intentionally preserves them.
- Many fields are override enables paired with override values, e.g. `*_OVRD*`, `*_EN`, `*_REG`; using a value mask without the corresponding enable bit may have no effect.
- Repeated lane definitions are easy to copy/paste incorrectly; lane prefix differences are semantically important even when masks are identical.
- Status fields such as `*_DONE`, `*_ACK`, `*_LOS`, `*_VALID`, and calibration counters should be treated as hardware-observed state, not configuration.

Study notes: read this file as a register map, not algorithmic code. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; values are extracted with `(reg & FIELD_MASK) >> FIELD_SHIFT` and written by shifting into the mask. Focus on register groups: power-control fields describe sequencing, ASIC override fields bridge digital control to PHY inputs, CDR/VCO fields relate to clock recovery and calibration, and ADPTCTL fields configure receiver adaptation/equalization.
