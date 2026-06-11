## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a register bitfield definition header for AMD DPCS 4.2.0 display/PHY hardware. It contains C preprocessor macros mapping hardware register fields to `__SHIFT` values and bit `MASK`s. The visible portion is mostly CR4 lane 1 definitions, with the tail of lane 0 TX analog/DCC fields at the beginning.

Important symbol pattern:

- `DPCSSYS_CR4_LANE{0,1}_...__FIELD__SHIFT`: bit offset for a register field.
- `DPCSSYS_CR4_LANE{0,1}_...__FIELD_MASK`: mask for that field, generally 16-bit wide register layouts.
- Names are grouped by comment headers such as `//DPCSSYS_CR4_LANE1_DIG_ASIC_TX_OVRD_IN_0`.

Major visible register groups:

- ASIC lane override/input/output: TX/RX loopback, request/ack, reset, disable, data enable, lane master, FIFO, async drive, HDMI mode, MPHY mode.
- TX power control: P-state definitions `P0`, `P0S`, `P1`, `P2`, power-up timing registers, DCC DAC controls, TX clock alignment, TX LBERT.
- RX power/control: RX P-state definitions, RX power-up timing, VCO calibration controls/status, CDR/DPLL controls, RX LBERT and alignment.
- RX adaptation/statistics: CTLE/VGA/ATT/DFE configuration, adaptation reset/status, slicer levels, DAC selectors, statistics counters and pattern match controls.
- Digital-to-analog override outputs: TX/RX analog power, VCO, calibration, EQ, term code, signal detect, MPHY, DCC DAC.
- Analog lane registers: TX measurement/power/ATB/DCC/term/misc fields and RX clock/CDR/power/slicer/calibration fields.

Dependencies are implicit: this header provides constants for driver code that performs MMIO register read/modify/write operations. No functions, types, includes, or build logic are visible in this chunk. The macros are ABI/binary-tooling relevant because they encode hardware register layout; changing a mask or shift changes the exact bits written to the GPU PHY.

Integration role: consumers likely combine these masks and shifts with register address headers and AMD DRM helper macros to set fields for display PHY bring-up, power-state transitions, calibration, test modes, and diagnostics. The lane-specific naming lets the same hardware concepts be addressed per lane without runtime field discovery.

Risks:

- Bitfield errors are high impact: an incorrect mask/shift can enable resets, loopback, power gating, calibration bypass, or reserved bits.
- Many fields are paired with `*_OVRD_EN`; writing the value bit without enabling the override may have no effect, while enabling override with stale value bits may force hardware into unintended states.
- Reserved/NC fields are explicitly named and masked; callers should avoid writing them unless required by hardware documentation.
- The file appears generated or register-spec-derived. Manual edits risk drifting from the ASIC register database.
- This is a partial chunk; register addresses, include guards, generator metadata, and adjacent lane/register definitions are not visible here.

Study notes:

- Read groups by lane, then by subsystem: `DIG_ASIC`, `DIG_TX_PWRCTL`, `DIG_RX_PWRCTL`, `DIG_RX_VCOCAL`, `DIG_RX_ADPTCTL`, `DIG_ANA_*`, and `ANA_*`.
- For each field, derive encoded values as `(value << SHIFT) & MASK`.
- The repeated lane 0/lane 1 structures suggest common per-lane programming sequences, but only the visible lane 1 definitions should be relied on from this chunk.
- Pay special attention to status fields such as `*_ACK`, `*_DONE`, `*_VALID`, calibration result bits, VCO status bits, and counter done bits when studying polling or bring-up logic elsewhere.
