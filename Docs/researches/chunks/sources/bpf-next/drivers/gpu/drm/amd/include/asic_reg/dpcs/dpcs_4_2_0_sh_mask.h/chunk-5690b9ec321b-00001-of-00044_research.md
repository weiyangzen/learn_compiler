## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This is an AMD GPU DRM ASIC register bitfield header for DPCS 4.2.0. The visible chunk defines only preprocessor constants: each register field has a `__SHIFT` value and a matching `_MASK`, used by driver code to compose, extract, or update MMIO register fields without hard-coded bit arithmetic.

Important symbol groups visible:

- Header guard: `_dpcs_4_2_0_SH_MASK_HEADER`.
- CR access blocks `DPCSSYS_CR0` through `DPCSSYS_CR4`: 16-bit `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA` fields.
- Panel power sequencing blocks `PWRSEQ0` and `PWRSEQ1`: GPIO enable/control/mask/A-Y registers, panel sequencing control/state/delay/reference divider registers, backlight PWM controls, PWM period, group lock/update bits, and spare registers.
- RDPCS transmitter blocks `RDPCSTX0`, `RDPCSTX1`, `RDPCSTX2`, and the beginning of `RDPCSTX3`: transmitter control, clock control, interrupt control, CR address/data, SRAM power control, scratch/spare, PHY control registers, DPALT control, PLL update override registers, fuse fields, lane byte-order fields, and generic PHY buses.

The file has no functions, structs, includes, or runtime logic. Its dependencies are implicit: C driver code must include this alongside the corresponding register-offset header so `_MASK` and `__SHIFT` constants can be applied to actual register addresses. The naming convention encodes the block, register, field, and operation suffix, for example `RDPCSTX0_RDPCSTX_PHY_CNTL6__RDPCS_PHY_DP_TX0_PSTATE_MASK`.

Integration role: this header is ABI/binary-tooling relevant because these constants describe hardware register layouts. The AMD display driver likely uses them through register access helpers/macros to configure DisplayPort/HDMI PHY lanes, PLLs, power sequencing, GPIO panel signals, PWM backlight behavior, interrupt masks, and DP Alt Mode access arbitration.

Risks:

- Values are hardware-contract data. A wrong mask or shift can silently program the wrong register bits.
- Many blocks are repeated with numeric prefixes; copy/paste or generator errors could affect only one instance.
- Some fields have overlapping naming patterns such as `..._MASK__SHIFT` and `..._MASK_MASK`, where the field itself is named `MASK`; consumers must distinguish field names from suffixes.
- Several fields control reset, power, clock, PLL, and fuse-derived PHY behavior. Incorrect use can break display bring-up or lane training.
- This chunk is partial and ends mid-definition at `RDPCSTX3_RDPCSTX_SPARE_MASK`, so no conclusion should be drawn about the complete file contents.

Study notes: read this as generated register metadata, not hand-written logic. Track repeated register schemas across `PWRSEQ0/1` and `RDPCSTX0/1/2/3`; they expose per-instance hardware blocks with mostly identical bit layouts. Focus on pairing masks with shifts and on multi-bit field widths: for example PWM counts and PLL fractional fields use 16-bit or wider masks, while lane enable/reset/status fields are mostly single-bit.
