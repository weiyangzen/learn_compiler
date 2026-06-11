## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 4.2.2, specifically the later portion of the file covering `DPCSSYS_CR4_SUPX_*`, `DPCSSYS_CR4_LANEX_*`, and analog lane control/status fields. It defines C preprocessor constants for register field shifts and masks only; there are no functions, structs, includes, or executable logic visible.

Important symbol pattern: each register block is introduced by a comment like `//DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_0`, followed by `#define`s named:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

Most fields are 16-bit register slices, with masks ending in `L` constants such as `0x0000FFFFL`, `0x00008000L`, and reserved fields documenting unused bit ranges. The visible chunk covers several hardware-control domains: retune status/configuration, MPLLA/MPLLB analog override outputs, ASIC lane/TX/RX override inputs and outputs, TX/RX power-state programming, TX/RX power-up timing, DCC DAC controls, RX VCO calibration, CDR/DPLL control/status, RX adaptation/equalization controls, statistics counters, MPHY controls, and low-level analog TX/RX override/test-bus fields.

Dependencies are implicit: this header is meant to be consumed by AMD DRM driver code that performs MMIO/register programming using matching register address definitions from nearby ASIC register headers. The masks and shifts must align with companion address headers and with register access helper macros elsewhere in the driver. No dependency declarations are visible in this chunk.

Its integration role is ABI/binary-tooling-relevant because these constants encode the hardware register layout. Driver code can use them to pack, mask, read, modify, and validate individual hardware bits without hard-coded literals. Incorrect definitions here would directly change GPU display PHY behavior, especially lane bring-up, PLL selection, equalization, calibration, power sequencing, signal detect, and loopback/debug paths.

Risks are mostly generated-header risks: a wrong mask/shift silently targets the wrong hardware bit; reserved masks may encourage accidental writes if used carelessly; repeated register families such as `P0/P0S/P1/P2`, `MPLLA/MPLLB`, and `TX/RX` are easy to confuse during manual edits. Some naming inconsistencies are visible, such as `ORVD` versus `OVRD`, lowercase field names in analog blocks, and `TRESH` spelling, but these may match generated hardware names and should not be normalized without checking consumers. The chunk is partial: it begins mid-definition and ends at an incomplete `DPCSSYS_CR4_LANEX_ANA_RX_ATB_FRC__` line, so file guards, includes, earlier definitions, and trailing definitions are not visible.

Study notes: treat this as a hardware contract, not hand-written application code. Learn the naming convention first: register prefix, field name, then `SHIFT` or `MASK`. When tracing usage, search for the full register prefix and for specific field names like `RX_VCO_CAL_DONE`, `TX_P2_ALLOW_VBOOST`, `EQ_OVRD_EN`, or `STAT_CNT_0`. Pay special attention to paired override/value fields: many controls require setting both a value bit and an override-enable bit for the value to take effect.
