## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR1_LANE2` RX-side fields and `C20_PHY_CR1_LANE3` TX/RX-side fields. There is no executable logic here; its role is to provide stable symbolic names for low-level register programming.

Important symbols are consistently paired as:

- `...__FIELD__SHIFT`: bit offset within a 16-bit register-like field.
- `...__FIELD_MASK`: bit mask for extracting or writing that field.

The visible register groups include:

- Lane 2 RX adaptation/stat/control fields:
  - `C20_PHY_CR1_LANE2_DIG_RX_ADPTCTL_*`
  - `C20_PHY_CR1_LANE2_DIG_RX_STAT_*`
  - `C20_PHY_CR1_LANE2_DIG_RX_IQC_CTL_*`
  - `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_*`
- Lane 3 ASIC TX override/input/output fields:
  - `C20_PHY_CR1_LANE3_DIG_ASIC_TX_OVRD_*`
  - `C20_PHY_CR1_LANE3_DIG_ASIC_TX_ASIC_*`
- Lane 3 TX power/control/status/test fields:
  - `C20_PHY_CR1_LANE3_DIG_TX_PWRCTL_*`
  - `C20_PHY_CR1_LANE3_DIG_TX_DCC_CTL_*`
  - `C20_PHY_CR1_LANE3_DIG_TX_STAT_*`
  - `C20_PHY_CR1_LANE3_DIG_TX_CLK_ALIGN_*`
  - `C20_PHY_CR1_LANE3_DIG_TX_LBERT_*`
- Lane 3 analog TX interface fields:
  - `C20_PHY_CR1_LANE3_DIG_ANA_XF_TX_*`
- Lane 3 ASIC RX override/input/output/equalization fields:
  - `C20_PHY_CR1_LANE3_DIG_ASIC_RX_OVRD_*`
  - `C20_PHY_CR1_LANE3_DIG_ASIC_RX_ASIC_*`
  - `C20_PHY_CR1_LANE3_DIG_ASIC_RX_EQ_*`
- Lane 3 RX power state fields:
  - `C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_RX_PSTATE_*`

The masks are mostly 16-bit values with `L` suffixes, such as `0xFFFFL`, `0x8000L`, or narrow masks like `0x0001L`. Many registers reserve unused high bits with explicit `RESERVED_*` shift/mask definitions, which helps generated register-access code preserve or identify unused fields.

Dependencies are implicit: consumers need this header plus the corresponding address/register-definition header that names the actual registers. This file only describes field layout, not register addresses, access methods, memory ordering, or MMIO helpers.

Integration role: this header is part of AMDGPU DRM display/PHY register programming. Driver code can combine these masks and shifts with read-modify-write helpers to configure PHY lane power states, TX/RX overrides, clock alignment, equalization, DCC calibration, signal detection, loopback, LBERT pattern generation, and statistics counters.

Risks:

- Any incorrect mask/shift can cause silent hardware misconfiguration.
- Reserved fields are defined, but callers must still avoid writing reserved bits unless the hardware spec requires it.
- The chunk begins mid-definition and ends mid-definition, so file-level guards, includes, generation metadata, and surrounding lane/register coverage are not visible.
- Names like `NUN_BIN_STEPS` appear exactly as visible; this may be a hardware naming typo or generated typo, but should not be “corrected” casually because downstream code may depend on the exact macro.
- These constants are ABI-adjacent for hardware programming: changing names or values can break low-level driver behavior even though there is no C logic.

Study notes: read the macro name from left to right as hierarchy: PHY instance, lane, digital/analog block, register, field. For example, `C20_PHY_CR1_LANE3_DIG_ASIC_RX_OVRD_EQ_IN_3__EQ_DFE_TAP3_MASK` identifies lane 3, RX ASIC override equalization input register 3, field `EQ_DFE_TAP3`. To set a field, consumers typically clear with `~MASK`, shift the value by `SHIFT`, then mask it before writing.
