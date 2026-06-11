## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.0. It defines `#define` constants for register field shifts and masks, mostly under `DPCSSYS_CR4_LANE2_*`, with the tail of `LANE1` and beginning of `LANE3` visible. The file has no functions or types in this excerpt; its purpose is ABI-like register access metadata for low-level display/PHY programming.

Important symbol pattern:

- Every register field is represented as:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Masks are 16-bit-wide in this chunk, usually expressed as `0x....L`.
- Visible register groups cover:
  - Lane override inputs/outputs: `DIG_ASIC_*_OVRD_IN_*`, `DIG_ASIC_*_OVRD_OUT_*`
  - TX/RX ASIC input/output mirrors: `TX_ASIC_IN_*`, `RX_ASIC_IN_*`, `*_ASIC_OUT_*`
  - TX/RX power states and timing: `TX_PWRCTL_TX_PSTATE_*`, `TX_PWRUP_TIME_*`, `RX_PWRCTL_RX_PSTATE_*`, `RX_PWRUP_TIME_*`
  - RX VCO calibration/status: `RX_VCOCAL_*`
  - RX CDR/DPLL controls: `RX_CDR_*`, `RX_DPLL_FREQ*`
  - RX adaptation/equalization/statistics: `RX_ADPTCTL_*`, `RX_STAT_*`
  - Analog TX/RX override, calibration, ATB measurement, termination, and status registers: `DIG_ANA_*`, `ANA_TX_*`, `ANA_RX_*`

Dependencies are implicit preprocessor dependencies only. Consumers must include this header alongside the corresponding address-definition header and register access helpers that know how to combine masks/shifts with MMIO reads/writes. The chunk itself depends on no C declarations.

Integration role: this header is a source of truth for bit packing/unpacking DPCS CR4 lane registers. Driver code can use these macros to set fields such as lane loopback, TX/RX request state, power enable bits, DFE/CTLE tuning, VCO calibration controls, analog measurement muxes, and status counters without hard-coding bit positions.

Risks:

- This file is mechanically repetitive and easy to corrupt with manual edits; one wrong mask or shift silently changes hardware programming.
- Many fields are reserved or named `NC*`; writing nonzero values through broad masks could affect undocumented hardware behavior.
- Several logical values span split fields across registers, for example TX/RX timing or term-code fields; consumers must reconstruct them carefully.
- The chunk starts mid-definition and ends mid-symbol, so this is only a partial view and cannot confirm include guards, generation provenance, or complete lane coverage.
- Lane 2 definitions are mostly mirrored by Lane 3 at the end; copy/paste or generation drift between lanes would be a key review target.

Study notes: treat this as register schema, not executable logic. Read symbol names by hierarchy: `DPCSSYS_CR4` block, `LANE<n>`, digital/analog subsystem, register, field. For usage research, search for the full macro prefix or a specific field such as `TX_P0_DATA_EN_MASK`, `RX_VCO_CAL_DONE_MASK`, or `RX_ADPTCTL_*` in driver code to see which fields are actively programmed.
