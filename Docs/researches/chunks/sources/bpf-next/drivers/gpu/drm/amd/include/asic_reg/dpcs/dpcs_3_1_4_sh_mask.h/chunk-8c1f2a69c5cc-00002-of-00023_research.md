## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 3.1.4, defining `*_SHIFT` and `*_MASK` constants for DisplayPort/PHY lane control registers. It contains no functions or data structures; its purpose is to let driver code compose, update, and decode MMIO/register values without hard-coded bit positions.

Important visible areas:

- Lane 1 RX power/VCO/adaptation/stat/analog fields:
  - `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_*`
  - `DPCSSYS_CR0_LANE1_DIG_RX_VCOCAL_*`
  - `DPCSSYS_CR0_LANE1_DIG_RX_CDR_*`
  - `DPCSSYS_CR0_LANE1_DIG_RX_ADPTCTL_*`
  - `DPCSSYS_CR0_LANE1_DIG_ANA_*`
- Lane 2 ASIC override/input/output fields:
  - `DPCSSYS_CR0_LANE2_DIG_ASIC_*`
  - TX/RX override inputs, ASIC inputs, status outputs, equalization, CDR/VCO inputs.
- Lane 2 TX/RX power, calibration, alignment, LBERT, CDR, DPLL, adaptation, and statistics fields:
  - `DPCSSYS_CR0_LANE2_DIG_TX_PWRCTL_*`
  - `DPCSSYS_CR0_LANE2_DIG_RX_PWRCTL_*`
  - `DPCSSYS_CR0_LANE2_DIG_RX_VCOCAL_*`
  - `DPCSSYS_CR0_LANE2_DIG_RX_ADPTCTL_*`
  - `DPCSSYS_CR0_LANE2_DIG_RX_STAT_*`

The symbols follow a consistent ABI-facing naming convention:

- Register namespace prefix: `DPCSSYS_CR0_LANE{N}_...`
- Field separator: `__FIELD`
- Shift macro suffix: `__SHIFT`
- Mask macro suffix: `_MASK`
- Masks are mostly 16-bit register fields with `L` suffix literals, e.g. `0x8000L`, `0x03FFL`.

Dependencies are implicit: this header is meant to be included by AMD DRM register programming code that also knows the corresponding register addresses, likely from a paired offset/header file. The chunk itself depends only on the C preprocessor and does not include other files in the visible text.

Integration role: these constants are hardware ABI definitions. Driver code can use them with helper macros for read-modify-write operations, field extraction, and register programming during PHY lane power sequencing, TX/RX training, CDR/VCO calibration, equalization/adaptation, signal detection, loopback/LBERT testing, and statistics collection.

Risks and cautions:

- This file is source-of-truth-like hardware metadata; changing masks or shifts can directly break display link bring-up, PHY calibration, lane training, or diagnostics.
- Many reserved fields are explicitly named and masked. Driver code should avoid writing reserved bits unless the hardware programming guide requires preserved values.
- Lane 1 and Lane 2 blocks are highly repetitive but not always identical; copy/paste assumptions can be wrong, e.g. `TX_P2_ALLOW_VBOOST` appears in Lane 2 `TX_PSTATE_P2` while lower power states use different fields.
- The chunk begins mid-definition and ends mid-line at `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_4...`, so file guards, includes, comments, earlier lane/register definitions, and later fields are not visible here.
- Some comments name registers without following field macros, especially several `DPCSSYS_CR0_LANE1_ANA_*` entries, indicating either reserved/undocumented registers or definitions omitted outside this chunk.

Study notes:

- Treat this as register schema, not executable logic.
- Group by lane first, then subsystem: `ASIC`, `TX_PWRCTL`, `RX_PWRCTL`, `RX_VCOCAL`, `RX_CDR`, `RX_ADPTCTL`, `RX_STAT`, `ANA`.
- For each field, value encoding is `((value << SHIFT) & MASK)`; extraction is `(reg & MASK) >> SHIFT`.
- Fields ending in `_OVRD_EN`, `_SELF_CLEAR_DISABLE`, `_ACK`, `_DONE`, `_VALID`, `_RESET`, and `_FAST_*` are especially relevant to hardware sequencing and polling logic.
