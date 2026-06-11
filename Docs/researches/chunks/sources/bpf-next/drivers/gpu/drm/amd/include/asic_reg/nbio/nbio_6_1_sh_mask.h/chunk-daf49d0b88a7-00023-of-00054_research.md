## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD DRM/NBIO register bitfield header. It defines C preprocessor constants for 16-bit hardware register fields: each visible register block has `__FIELD__SHIFT` and `__FIELD_MASK` macros used to pack, extract, or preserve fields when programming NBIO/PHY registers.

Important visible symbol families:

- `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANE3_*`: RAWLANE3 digital PCS/PMA controls for TX/RX overrides, PCS input/output handshakes, adaptation, lane number, IRQ status/clear/mask, and FSM status/fast-calibration flags.
- `*_DIG_AON_*`: always-on lane calibration/readback values, including RX adaptation results, DFE tap values, slicer controls, PLL coarse tune, RTUNE values, and common calibration status.
- `DWC_E12MP_PHY_X4_NS_X4_0_SUPX_*`: supervisor/common PHY register fields for refclk override, MPLLA/MPLLB configuration, SSC, PLL power/calibration timing, RTUNE, analog override/status, bandgap, and ATB measurement switches.
- `DWC_E12MP_PHY_X4_NS_X4_0_LANEX_*`: generic lane interface fields for ASIC TX/RX overrides, equalization, TX/RX power-state programming, VCO calibration, DPLL/CDR controls, LBERT test controls, and status outputs.

The file has no functions, types, includes, or executable logic in this chunk. Its dependencies are the C preprocessor and downstream driver code that combines these masks/shifts with register addresses defined elsewhere. The `L` suffix on masks makes constants long integer literals, matching common Linux register-header style.

Integration role: this header is ABI/binary-tooling-relevant because it encodes the hardware register layout. Callers should use these constants for read-modify-write operations instead of hard-coded bit positions. The visible naming convention ties each field directly to a hardware register name, which makes generated register access code and diagnostics easier to correlate with ASIC documentation.

Risks:

- A wrong mask or shift silently programs the wrong hardware bit; there is no type safety.
- Many fields are reserved, so consumers must preserve reserved bits unless hardware documentation says otherwise.
- TX/RX, MPLLA/MPLLB, override/ASIC input, and P0/P0S/P1/P2 blocks are highly repetitive; copy-paste mistakes are easy to miss.
- The chunk starts mid-definition and ends at a truncated `DWC_E12MP_PHY_X4_NS_X4_0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG...` macro, so surrounding guards, address definitions, and the rest of the ADPTCTL fields are not visible here.

Study notes: read this as a register schema, not normal C logic. Group by prefix first (`RAWLANE3`, `SUPX`, `LANEX`), then by subsystem (`TX`, `RX`, `MPLL`, `RTUNE`, `PWRCTL`, `CDR`). For any field update, derive the value with `(value << SHIFT) & MASK` and combine it with a read-modify-write that preserves unrelated and reserved bits.
