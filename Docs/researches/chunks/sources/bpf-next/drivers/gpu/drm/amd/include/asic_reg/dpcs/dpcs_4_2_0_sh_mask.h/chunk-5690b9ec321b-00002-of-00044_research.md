## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a C preprocessor register bitfield header for AMD DPCS/DCIO display hardware. It defines `__SHIFT` and `_MASK` constants for 32-bit MMIO register fields, with register groups separated by comments such as `addressBlock: dpcssys_dpcs0_rdpcstx4_dispdec`.

Purpose: provide symbolic bit positions and masks for low-level driver code that reads, writes, or composes hardware register values. No functions, structs, includes, or executable logic are visible in this chunk.

Important symbol groups:
- `RDPCSTX3_*`: tail of the RDPCS TX3 register block, covering PHY control, PLL update override, DPALT control, SRAM/fuse values, per-lane TX reset/disable/clock/data/request/ack fields, lane byte order, and generic PHY buses.
- `RDPCSTX4_*`: a near-complete RDPCS TX4 block with the same register layout pattern as TX3. Key registers include `RDPCSTX4_RDPCSTX_CNTL`, `CLOCK_CNTL`, `INTERRUPT_CONTROL`, `PHY_CNTL0` through `PHY_CNTL17`, `PHY_FUSE0` through `PHY_FUSE3`, DPALT reserved control mirrors, and PLL update override fields.
- `DC_*`, `UNIPHY*_*`, `DCIO_*`: DCIO display-controller interface controls for generic clock selection, UNIPHY channel inversion/crossbar routing, write-command delay, pin straps, intercept state, GSL/genlock/swaplock pad controls, and soft resets.
- `DC_GPIO_*`: GPIO mask/value/enable/output definitions for generic GPIOs, DDC1-DDC5, DDCVGA, genlock, HPD, power sequencing, AUX pad control, RX enable, pull-up enable, and pad strength.
- `DCIO_UNIPHY1_*` / `DCIO_UNIPHY2_*`: reserved UNIPHY macro control registers, each exposing a full-register `UNIPHY_MACRO_CNTL_RESERVED` field with mask `0xFFFFFFFFL`. The chunk ends mid-definition in the `UNIPHY2` reserved series.

Dependencies and integration role:
- The only visible dependency is the C preprocessor. These constants are intended to be included by AMD DRM/DC register-access code that already knows register addresses and MMIO helpers.
- The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, enabling generic field macros to shift/mask values without hard-coded numeric literals.
- Register families are laid out repetitively by lane or instance, which lets driver code share logic across lanes `0..3`, DDC pads, HPD pins, and RDPCS TX instances.

Risks:
- These constants are hardware ABI: a wrong mask or shift can silently program the wrong bit, affect adjacent fields, or break display PHY/link bring-up.
- Some field names naturally end in `_MASK`, producing symbols like `...__RDPCS_TX_FIFO_ERROR_MASK_MASK`; consumers must distinguish the field name from the generated mask suffix.
- Literals use `L` suffix and include high-bit masks such as `0x80000000L`/`0xFFFFFFFFL`; code should use unsigned-width register types to avoid signedness surprises.
- The file is highly repetitive, so copy-generation errors between `RDPCSTX3`, `RDPCSTX4`, UNIPHY, DDC, and HPD blocks are a realistic review concern.

Study notes:
- Read each pair as: extract with `(reg & FIELD_MASK) >> FIELD_SHIFT`; write by clearing `FIELD_MASK` then OR-ing `(value << FIELD_SHIFT) & FIELD_MASK`.
- Per-lane RDPCS fields commonly occupy byte-spaced lanes: lane0 at bits `0..7`, lane1 at `8..15`, lane2 at `16..23`, lane3 at `24..31`.
- `*_CNTL3`, `*_CNTL4`, `*_CNTL5`, and `*_CNTL6` are especially important for PHY lane state, electrical settings, data enable, rate/width, power state, MPLL enable, and DPALT/refclk control.
- GPIO/DDC/AUX/HPD blocks define pad behavior and signal routing rather than high-level display policy; use them as exact hardware field references, not as semantic documentation of the display stack.
