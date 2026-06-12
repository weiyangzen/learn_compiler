# Chunk Research: chunk_02fc18f89dbb_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`, lines 2385-4768.

## Scope

This chunk is a generated-style register bitfield mask header fragment for AMD DPCS/DCIO display hardware. It begins in the `RDPCSTX3` transmit block at `RDPCSTX3_RDPCSTX_CNTL2`, covers the remainder of the `RDPCSTX3` block, all of the structurally parallel `RDPCSTX4` block, then enters DCIO display decode, chip-level GPIO/DDC/HPD/AUX pad control, and the start of DCIO UNIPHY reserved macro-control blocks. The range ends inside the `DCIO_UNIPHY2` reserved register sequence.

## APIs and Entry Points

This chunk exposes no C functions, structs, or runtime entry points. Its public surface is preprocessor register metadata:

- `*_SHIFT` macros provide the bit offset for each hardware register field.
- `*_MASK` macros provide the pre-shifted bit mask for each hardware register field.
- Register groups are identified by comments such as `//RDPCSTX4_RDPCSTX_PHY_CNTL3` and address-block comments such as `// addressBlock: dpcssys_dcio_dcio_dispdec`.

Consumers are expected to include this header with the companion address header and use these macros through AMDGPU/DC register helpers that compose, mask, and shift fields for MMIO access. The declarations are intentionally data-only and do not enforce read/write direction, reset values, or sequencing.

## Control Flow

There is no executable control flow in this range. The only ordering is the hardware register layout order:

- Lines 2385-2856 finish the `dpcssys_dpcs0_rdpcstx3_dispdec`-style `RDPCSTX3` block. The visible fields cover control/status, DPALT/DMCU access gating, PHY reset/power/loopback/lane controls, MPLLB PLL programming, PHY fuse/equalization values, DPALT reserved mirrors, byte order control, and PLL update override registers.
- Lines 2859-3670 define `dpcssys_dpcs0_rdpcstx4_dispdec`. `RDPCSTX4` repeats the same control, clock, interrupt, CR address/data, SRAM, scratch/spare, PHY control, fuse, DPALT, byte-order, and PLL-update override fields seen for `RDPCSTX3`, with the macro prefix changed to `RDPCSTX4`.
- Lines 3673-3806 define `dpcssys_dcio_dcio_dispdec` generic DCIO and UNIPHY routing fields: generic clock selectors, DCIO clock gates, reference-clock output selection, UNIPHY A-E channel inversion and xbar source selectors, write-command delay, pinstrap fields, intercept state, backlight frame-start selection, GSL/genlock/swaplock pad controls, and DCIO soft reset.
- Lines 3809-4742 define `dpcssys_dcio_dcio_chip_dispdec` chip-level GPIO and pad controls: generic GPIO A/EN/Y/MASK registers, DDC1-DDC5 and DDCVGA GPIO/AUX pad mode controls, GENLK and HPD GPIO controls, power-sequence GPIO controls, pad strength controls, AUX/I2C electrical tuning controls, RX enable and pull-up enable fields, and `AUXI2C_PAD_ALL_PWR_OK` status bits.
- Lines 4745-4768 start UNIPHY macro reserved register definitions. `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` are fully visible, and `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through the shift macro for `RESERVED6` are visible before the chunk ends.

## State

The state represented here is hardware register state, not software-owned variables:

- `RDPCSTX3` and `RDPCSTX4` state covers transmitter reset, FIFO enable/start, lane packing/bit ordering, clock gates, interrupt status/clear/masks, CR bus data/address windows, SRAM power state, PHY power-good/status bits, per-lane DP TX reset/disable/data/REQ/ACK state, lane polarity/termination/rate/width/detect-RX settings, PLL/MPLLB fractional-N and spread-spectrum programming, fuse/equalization fields, and DPALT access/blocking state.
- DCIO state covers generic clock muxing, reference clock output muxing, UNIPHY channel inversion and xbar routing, pinstrap-derived feature/status bits, intercept state for power sequencers and RDPCS TX display controllers, GSL/genlock/swaplock pad muxing, and soft reset bits for UNIPHY/DSYNC/PWRSEQ units.
- Chip GPIO state covers generic GPIO, DDC, VGA DDC, GENLK, SWAPLOCK, HPD, PWRSEQ, AUX, and I2C pad ownership/output/enable/input/mask/pull/power/electrical tuning bits.
- UNIPHY macro-control reserved registers are represented as full 32-bit fields. Their semantic state is intentionally opaque in this header.

## Dependencies

This header fragment depends on conventions established elsewhere in the AMDGPU register stack:

- Companion register-address headers provide the actual MMIO register offsets for names such as `RDPCSTX4_RDPCSTX_PHY_CNTL3`; this file only provides field masks and shifts.
- AMDGPU/DC register access helpers are expected to combine `*_MASK` and `*_SHIFT` values when reading or writing fields. This file does not define helper macros such as field set/get operations.
- The macro names depend on generated ASIC register naming conventions: `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- Hardware programming sequences for DPCS, DPALT, PHY, DCIO, UNIPHY, DDC/AUX, HPD, and power sequencing are outside this chunk. This chunk only names the bit positions those sequences manipulate.
- The chunk is contiguous with earlier and later parts of the same oversized header. Earlier lines define previous RDPCSTX blocks and likely shared patterns; later lines continue UNIPHY2 and subsequent address blocks.

## Risks and Edge Cases

- The chunk begins mid-register-block at `RDPCSTX3_RDPCSTX_CNTL2`; the earlier `RDPCSTX3` control, clock, interrupt, CR, SRAM, scratch, and spare definitions are outside the range. Consumers need the whole header for a complete `RDPCSTX3` view.
- The chunk ends mid-register definition sequence after `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6__...__SHIFT`; the matching mask and later UNIPHY2 reserved registers are in the next chunk. A per-file report must not treat the UNIPHY2 block as complete from this slice alone.
- Multiple field names include `MASK_MASK` because the hardware field itself is named `..._MASK` and the generated suffix also appends `_MASK`. This is expected but can confuse scripts that assume only one `MASK` suffix.
- Many hardware fields imply side effects if written in the wrong order, especially reset, power, PLL, FIFO, interrupt clear, DPALT access-block, DDC/AUX pad mode, and HPD controls. The header does not encode sequencing, volatility, read-only status, write-one-to-clear behavior, or reserved-bit preservation requirements.
- Full-width reserved fields such as `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*__UNIPHY_MACRO_CNTL_RESERVED_MASK 0xFFFFFFFFL` expose all bits as a named field, but the safe programming policy for those registers is not visible here.
- RDPCSTX3 and RDPCSTX4 are near-identical. Manual edits or generated drift between the two blocks would be easy to miss; consumers should avoid hand-maintaining duplicated constants.
- Several fields have sparse/nonuniform bit placement, for example HPD A/Y bits and generic GPIO D-G bits. Code that assumes dense channel numbering from register names alone could use the wrong shift.

## Unresolved Cross-Chunk References

- The start of the `RDPCSTX3` block is in the previous chunk, including the address-block comment and earlier control/clock/interrupt/SRAM macros.
- The continuation of `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED6` and the rest of the UNIPHY2 block are in the next chunk.
- Any companion address definitions for these field macros are outside this file fragment, likely in the corresponding `dpcs_4_2_0_offset.h` or similar generated ASIC register headers.
- The driver code that uses these masks for DPCS/DPALT/PHY/DCIO/GPIO programming is outside this chunk, so read/write direction, reset defaults, and required ordering remain unresolved.
- Other RDPCSTX instances outside this line range are needed to confirm whether the RDPCSTX3/RDPCSTX4 repetition is fully consistent across all transmitters.
