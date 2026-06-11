## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register bitfield header. It defines C preprocessor constants for register field shifts and masks, mostly for a Synopsys/DWC `E12MP_PHY_X4_NS_X4_1` PCIe/PHY block. There is no executable logic here: the file supplies ABI/hardware-facing symbolic names used by driver code to compose, extract, and preserve bitfields in MMIO/register accesses.

Important visible symbol families:

- `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_*` and `*_MPLLB_*`: MPLL A/B calibration, override, status, timing threshold, coarse tune, and spread-spectrum clocking fields.
- `DWC_E12MP_PHY_X4_NS_X4_1_SUP_ANA_*`: shared analog controls for MPLL, RTUNE, measurement switches, bandgap, and analog test bus fields.
- `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_RTUNE_*`: receiver/transmitter termination tuning config, set values, and status fields.
- `DWC_E12MP_PHY_X4_NS_X4_1_LANE0_*`: lane 0 digital/analog TX/RX override, ASIC input/output mirror fields, power state controls, RX VCO calibration, CDR, adaptation, stat counters, equalization, slicer, and analog measurement controls.
- The chunk begins in the middle of a prior macro and ends in the middle of `LANE1_DIG_ASIC_RX_OVRD_IN_0`, so this is only a partial view.

The dominant convention is paired `__FIELD__SHIFT` and `__FIELD_MASK` definitions. Values are 16-bit-oriented masks with `L` suffixes, for example `0x8000L`, `0x03FFL`, and `0xFFFFL`. Multi-bit fields use masks aligned to the corresponding shift, while reserved fields are also named and masked, which helps preserve or clear undocumented bits explicitly when needed.

Dependencies are purely preprocessor-level: these macros depend on C compilation units including this header and likely companion address/register-definition headers. This chunk itself includes no `#include`, types, functions, structs, or enum definitions. Integration is through AMDGPU NBIO/PCIe PHY programming code that reads/writes registers using these masks and shifts.

Risks and maintenance concerns:

- These constants are hardware ABI: an incorrect mask or shift can silently misprogram clocks, PLLs, lane power states, equalization, or calibration.
- Many names are mechanically repeated across MPLLA/MPLLB and lane 0/lane 1; copy-generation errors are hard to spot by review alone.
- Reserved masks are visible and should be treated carefully. Driver code should avoid writing arbitrary values into reserved fields unless hardware documentation explicitly requires it.
- Override fields such as `*_OVRD_*`, `*_OVRD_EN`, `FAST_*`, `SKIP_*`, and calibration reset bits are especially sensitive because they can bypass normal PHY state-machine behavior.
- Because this is a partial chunk, no conclusion can be drawn about include guards, address macros, lane 2/3 coverage, or whether all masks are consumed.

Study notes:

- Read macro names from right to left: block/register/field, then either `SHIFT` or `MASK`.
- The visible PHY areas are PLL setup, spread spectrum, RTUNE, TX/RX lane overrides, power sequencing, VCO/CDR calibration, RX adaptation/equalization, stat sampling, and analog test/measurement.
- For usage, search call sites for exact register prefixes like `MPLL_PWR_CTL_STAT`, `RX_ADPTCTL_*`, or `TX_PWRCTL_*`; expect bitfield helpers to combine `value << SHIFT` with `MASK`.
- Treat this file as generated register metadata, not hand-authored behavior. Verification should compare against the authoritative register spec or generator output, not against style expectations alone.
