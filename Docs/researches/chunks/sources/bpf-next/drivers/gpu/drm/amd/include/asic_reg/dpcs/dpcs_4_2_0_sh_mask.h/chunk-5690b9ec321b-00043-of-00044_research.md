## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

Partial chunk of an AMDGPU DPCS 4.2.0 ASIC register bitfield header. It defines C preprocessor constants for register field shifts and masks, mostly 16-bit fields represented as `0x...L` masks. The visible content is data-only ABI/hardware interface description, not executable logic.

Important symbols are grouped by comment headers naming registers, with pairs like `...__FIELD__SHIFT` and `...__FIELD_MASK`. Major visible register families include:

- `DPCSSYS_CR4_LANEX_DIG_ASIC_*`: lane-level TX/RX ASIC input, output, override, loopback, equalization, VCO/CDR, and lane control fields.
- `DPCSSYS_CR4_LANEX_DIG_TX_PWRCTL_*` and `RX_PWRCTL_*`: TX/RX power-state enables, resets, timing controls, DCC DAC controls, and power-up delays.
- `DPCSSYS_CR4_LANEX_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields.
- `DPCSSYS_CR4_LANEX_DIG_RX_CDR_*`: CDR phase detector, SSC, DPLL gain/frequency/bounds, and status fields.
- `DPCSSYS_CR4_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status for CTLE, VGA, ATT, DFE taps, slicers, DAC control, and reset.
- `DPCSSYS_CR4_LANEX_DIG_ANA_*` and `DPCSSYS_CR4_LANEX_ANA_*`: analog TX/RX override/status/measurement controls, termination, equalization, VCO, DAC, ATB, and calibration fields.
- `DPCSSYS_CR4_RAWMEM_*` and `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_*`: raw ROM/RAM data fields and raw lane PCS TX/RX override/PCS interface bitfields.

Dependencies are implicit: these macros are intended to be consumed by AMDGPU display/PHY register access code and usually paired with address-definition headers for the same ASIC block. This chunk itself includes no includes, functions, structs, or type definitions.

Integration role: the header provides stable symbolic names for bit packing/unpacking register values. Driver code can use these masks and shifts to program DisplayPort/PHY lane state, link training, RX/TX power sequencing, clock/data recovery, equalization, analog calibration, and diagnostic counters without hard-coding numeric bit positions.

Risks and caveats:

- The chunk starts and ends mid-file. The first visible line appears truncated, and the last macro `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_PCS_IN_3__EQ_CTLE_BOOST_MASK` is cut off before its value.
- Field names with `RESERVED`, `NC`, and typo-like names such as `ORVD` should not be “cleaned up” casually; consumers may depend on generated names matching hardware database output.
- Mask/shift correctness is hardware-contract critical. A single wrong bit can misprogram PHY power, reset, calibration, or lane training behavior.
- Many registers expose override-enable pairs; setting a value field without its matching `*_OVRD_EN` bit may have no effect, while setting override bits unintentionally can bypass normal hardware/firmware sequencing.

Study notes: treat this file as generated register metadata. Review it together with the corresponding address header and register access helpers. When tracing behavior, search for the exact macro prefix, then confirm whether code writes raw values, uses helper macros, or relies on paired enable/value fields.
