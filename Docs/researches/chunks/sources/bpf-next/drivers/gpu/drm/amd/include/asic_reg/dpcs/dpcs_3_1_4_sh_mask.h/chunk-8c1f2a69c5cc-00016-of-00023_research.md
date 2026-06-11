## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

Partial-view notes for this chunk only. It is a large macro table, not executable logic: the visible content defines `__SHIFT` and `__MASK` constants for DPCS 3.1.4 register bitfields, mostly for `DPCSSYS_CR2` lane-specific RX/TX control/status blocks. The chunk starts mid-definition and ends mid-definition, so boundary artifacts in the excerpt should not be treated as file errors.

- **Purpose**
  - Acts as a register-field dictionary for low-level AMD DRM code that programs DPCS hardware.
  - Encodes bit positions and masks for per-register fields, using a strict naming scheme like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
  - The visible portion covers mostly `LANE1` and `LANE2`, suggesting a repeated per-lane hardware layout.

- **Important symbol families visible**
  - `...DIG_RX_VCOCAL_RX_VCO_CAL_*`: RX VCO calibration controls, timing, and status (`CTRL_0/1/2`, `TIME_0/1`, `STAT_0/1/2`).
  - `...DIG_RX_CDR_*`: clock/data recovery tuning and status, including SSC-related counters and gain overrides.
  - `...DIG_RX_ADPTCTL_*`: RX adaptation controls for CTLE, VGA, attenuation, DFE taps, slicers, DAC selection, and adaptation reset/status.
  - `...DIG_RX_STAT_*`: match/mask/statistics sampler controls and counters.
  - `...DIG_TX_PWRCTL_*` and `...DIG_RX_PWRCTL_*`: per-power-state enable bits and bring-up timing fields for TX/RX.
  - `...DIG_ANA_TX_*`, `...DIG_ANA_RX_*`, `...DIG_ANA_SIGDET_*`, `...DIG_ANA_MPHY_*`: analog override/control/status surfaces.
  - `...LBERT_*`: loopback/BERT control and error counters.
  - `...ASIC_*_OVRD_*` and `...ASIC_*_ASIC_*`: digital override/ASIC-facing handshake/control fields.

- **Configuration shape**
  - Nearly every field is represented by a `SHIFT` and `MASK` pair; masks in this excerpt are all 16-bit-wide values with `L` suffixes.
  - Many registers expose explicit `RESERVED_*` or `NC*` fields, meaning callers likely need read-modify-write discipline to avoid corrupting undocumented bits.
  - Lane symmetry is strong: `LANE2` definitions largely mirror the earlier `LANE1` blocks with the same field structure.

- **Dependencies and integration role**
  - This header has no runtime behavior by itself; it is consumed by register-programming code elsewhere.
  - Its naming assumes companion code that already knows register addresses and performs bitfield packing/unpacking.
  - In practice this file is part of the hardware ABI surface of the driver: wrong constants here would directly misprogram silicon.

- **Risks**
  - High copy/paste/autogen surface: the file is extremely repetitive, so human review is hard and lane-to-lane drift would be easy to miss.
  - No type safety: `SHIFT` and `MASK` macros are plain preprocessor constants, so mixing fields from adjacent registers or lanes is easy.
  - Reserved-field exposure is a real hazard; writing full constants instead of masked updates could stomp unknown hardware state.
  - The partial excerpt begins with a truncated line (`CAL_BOUNCE_CNT_MASK`) and ends mid-macro block, so chunk-only parsing is incomplete by construction.

- **Study notes**
  - Read this as a schema, not algorithmic code.
  - Best way to study it is by subsystem: VCO calibration, CDR, adaptation, statistics, power-state sequencing, then analog overrides.
  - Compare `LANE1` and `LANE2` blocks to understand the canonical per-lane register pattern.
  - When following call sites, check whether they use `SHIFT`/`MASK` pairs consistently and whether they preserve `RESERVED_*` bits.
