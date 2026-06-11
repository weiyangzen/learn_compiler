## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register bitfield header. It defines `#define` constants for shift positions and masks used to pack, unpack, and update 16-bit hardware register fields for DWC E12MP PHY lane registers, mainly `X4_NS_X4_1_LANE2` and the beginning of `LANE3`.

Important symbol pattern: each hardware register block has `__FIELD__SHIFT` and `__FIELD_MASK` macros. Visible groups cover RX CDR/DPLL controls, RX adaptation controls, status counters, TX/RX analog override outputs, ASIC override/ASIC input/output views, TX/RX power-state controls, VCO calibration controls/status, LBERT controls, and lane loopback controls. Masks are mostly 16-bit values with `L` suffixes, matching MMIO bit manipulation conventions.

There are no functions, structs, or includes in this chunk. Its dependencies are implicit: C preprocessor consumers in AMD GPU driver code include this header alongside address-definition headers and use these macros with register read/modify/write helpers. The integration role is ABI- and hardware-facing: the macro names encode the exact hardware register contract, so driver code can set fields such as `TX_P*_ANA_*`, `RX_P*_ANA_*`, `CDR_*`, `DFE_*`, `VCO_*`, and status bits without hard-coded numeric shifts.

A notable structure is the repeated lane layout. `LANE2` definitions transition into equivalent `LANE3` definitions with nearly identical fields and masks, suggesting per-lane replicated PHY register maps. This repetition is important for multi-lane programming but creates high risk if generated data is edited manually.

Risks: wrong masks or shifts can corrupt adjacent reserved or control bits, causing link bring-up, CDR lock, equalization, power-state, or calibration failures. Reserved masks are explicitly present and should not be written casually. Several fields are enable/override bits, so stale override values could force analog/TX/RX behavior away from normal ASIC control. Because this is only a chunk, file guards, includes, address macros, and consumers are not visible.

Study notes: treat this file as register metadata, not logic. When reading call sites, look for macros ending in `_MASK` and `_SHIFT` paired with helpers that compose field values. Compare lane 2 and lane 3 definitions before assuming a field is lane-invariant. For hardware debugging, the most relevant visible clusters are `DIG_RX_CDR_*`, `DIG_RX_ADPTCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_TX_PWRCTL_*`, and `DIG_RX_PWRCTL_*`.
