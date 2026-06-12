# Chunk Research: chunk_003b397e71c4_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 7972-10481

## Scope

This chunk is a generated-style slice of the DCN 1.0 register offset header. It defines MMIO register offset macros and matching `_BASE_IDX` macros for display I/O blocks. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range contains 2,426 `#define` lines: 1,213 register offset macros and 1,213 matching `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `2`, which indicates these registers are addressed through the same SOC15 register base segment expected by DCN display code.

The chunk begins in the middle of `dce_dc_dio_dp_aux1_dispdec`, continues through AUX2-AUX6, covers DIG0-DIG6 and DP0-DP6, includes most of the global DCIO block, and ends immediately after the first two register macros of `dce_dc_dcio_dcio_chip_dispdec`.

## APIs And Data Defined

This header exports preprocessor constants used by AMDGPU DCN 1.0 code to form register addresses. The API surface is the macro naming convention:

- `mm<REGISTER>`: register offset within the relevant ASIC register base segment.
- `mm<REGISTER>_BASE_IDX`: base-index selector paired with the offset; all visible values are `2`.

Major register families in this range:

- Partial `DP_AUX1` tail: `AUX_DPHY_RX_CONTROL0/1`, TX/RX status, and GTC sync status/error registers. Earlier `DP_AUX1` control/data registers are before this chunk.
- Complete `DP_AUX2` through `DP_AUX6` blocks: each has 17 register offsets covering AUX control, software control/status/data, LS status/data, DPHY TX/RX controls/status, and GTC sync status/error handling.
- `DIG0` through `DIG6` blocks: each instance has 82 register offsets covering digital front-end control, output CRC, test/random patterns, FIFO status, HDMI packet/control/status registers, AFMT audio/infoframe/generic packet registers, digital back-end enable/control, TMDS controls, version/lane enable, and AFMT VBI controls.
- `DP0` through `DP6` blocks: each instance has 69 register offsets covering DisplayPort link control, pixel format, MSA colorimetry/misc/timing/VBID, stream control, DPHY training/symbol/scrambler/CRC controls, secondary data packet controls, audio M/N readback/programming, MST/MSE rate and slot allocation controls, HBR2 pattern controls, MSA timing parameters, MSO/DSC controls, debug bus control, and late secondary-packet controls.
- Global `dce_dc_dcio_dcio_dispdec` block: DC generic/refclk/debug registers; UNIPHY A-G link and channel crossbar controls; DCIO write-command delay, pin straps, DVO data config, LVTMA power sequencing, backlight PWM controls, genlock/swaplock pad controls, clock/soft-reset/DPHY select; UNIPHY and AUX impedance calibration; DPCS TX/RX interrupts; DCIO semaphores 0-7; and USB-C flip enable selection.
- Start of `dce_dc_dcio_dcio_chip_dispdec`: `mmDC_GPIO_GENERIC_MASK` and `mmDC_GPIO_GENERIC_A`; the remaining GPIO chip block is outside this chunk.

The repeated DIG/DP instance offsets follow a regular stride pattern. For example, DIG front-end starts at `mmDIG0_DIG_FE_CNTL` `0x2068`, then `mmDIG1_DIG_FE_CNTL` `0x2168`, through `mmDIG6_DIG_FE_CNTL` `0x2668`. DP link control similarly runs from `mmDP0_DP_LINK_CNTL` `0x2108` through `mmDP6_DP_LINK_CNTL` `0x2708`.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor also has no conditionals or include-guard logic within the requested range. The only ordering is the generated register-map order:

1. Finish the already-open AUX1 block.
2. Define complete AUX2-AUX6 blocks.
3. Alternate complete DIGn and DPn blocks for n = 0 through 6.
4. Define the global DCIO block.
5. Start the DCIO chip GPIO block.

Runtime control flow lives in consumers that include this header and choose which link/encoder/AUX/DCIO instance to program.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read hardware, write hardware, take locks, or mutate driver state.

The constants indirectly control hardware state when consumer code passes these macros to register read/write helpers. Mistakes in this range would affect:

- AUX transactions and AUX DPHY programming for DP AUX instances 1-6.
- HDMI packet generation, AFMT audio/infoframe generation, TMDS programming, DIG lane enablement, and digital front/back-end controls for seven DIG instances.
- DisplayPort link setup, stream enablement, DPHY link training, CRC/debug, MST/MSE slot/rate programming, DSC/MSO controls, and secondary packet emission for seven DP instances.
- Global display I/O functions such as UNIPHY routing, DCIO resets, reference clocks, backlight PWM, panel power sequencing, impedance calibration, DPCS interrupts, semaphores, and USB-C flip selection.

Because these are offset macros rather than field masks, consumers depend on the invariant that each `mm*` value identifies the correct register address for the matching field layout in `dcn_1_0_sh_mask.h`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h` provides the field shift/mask definitions for the registers whose offsets are defined here.
- DCN 1.0 display code includes this header directly, including `display/dc/irq/dcn10/irq_service_dcn10.c`, `display/dc/gpio/dcn10/hw_factory_dcn10.c`, `display/dc/gpio/dcn10/hw_translate_dcn10.c`, and `display/dc/resource/dcn10/dcn10_resource.c`.
- Some newer GPIO translation code also includes this DCN 1.0 offset header, such as `display/dc/gpio/dcn20/hw_translate_dcn20.c`, so these symbols may be reused as a compatibility baseline beyond the original DCN 1.0 path.
- Register helper macros in AMD display code rely on the `mm` prefix and `_BASE_IDX` pairing to build register descriptors and call SOC15 register accessors.
- SOC15 IP base definitions provide the higher-level base address associated with base index `2`; this header supplies only per-register offsets.
- Hardware register database generation is an external dependency. The file is structured as generated register metadata, and local source alone does not prove that an offset matches silicon documentation.

## Risks And Invariants

- Boundary risk: line 7972 is a `_BASE_IDX` macro for `mmDP_AUX1_AUX_DPHY_TX_CONTROL`, whose offset is before the requested range. A report or tool that treats this chunk as self-contained will see a base-index macro without its paired offset.
- Boundary risk: line 10481 defines `mmDC_GPIO_GENERIC_A`, but its `_BASE_IDX` and the rest of the `dce_dc_dcio_dcio_chip_dispdec` GPIO block are after this range.
- The one-to-one pairing between `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` is an important generated-header invariant. Within the visible range there are 1,213 offsets and 1,213 base-index macros, but two pairs cross chunk boundaries.
- All visible `_BASE_IDX` values are `2`. Changing one value independently would route a register access through the wrong register base even if the offset value remained correct.
- The DIG and DP blocks are highly repetitive across instances 0-6. Copy/paste or generation errors can be subtle because most names differ only by instance number and the offsets follow regular strides.
- DP/AUX/DIG registers include control, status, interrupt, DPHY, clocking, audio, packet, and training surfaces. Wrong offsets can cause failed display bring-up, bad link training, corrupted HDMI/DP packets, stale status polling, or writes to unrelated display hardware.
- DCIO registers are global rather than per-link. Incorrect offsets for `DCIO_SOFT_RESET`, `DCIO_DPHY_SEL`, impedance calibration, semaphores, or UNIPHY crossbar/link controls could affect multiple display outputs at once.
- Offset headers must stay synchronized with the matching shift/mask header and with instance tables in DCN resource, GPIO, link, and IRQ code. A correct field mask with an incorrect offset is still a hardware programming bug.
- Macro namespace is global after inclusion. Including incompatible ASIC-family offset headers in the same translation unit can create duplicate macro definitions or silently select wrong offsets.

## Unresolved Cross-Chunk References

- The beginning of `dce_dc_dio_dp_aux1_dispdec`, including `mmDP_AUX1_AUX_CONTROL` through `mmDP_AUX1_AUX_DPHY_TX_CONTROL`, is before this chunk.
- `mmDP_AUX1_AUX_DPHY_TX_CONTROL_BASE_IDX` appears at the first line of this chunk, but its offset macro is immediately before the range.
- The remainder of `dce_dc_dcio_dcio_chip_dispdec` follows this chunk, beginning with the missing `_BASE_IDX` for `mmDC_GPIO_GENERIC_A` and continuing through DDC/GPIO-related registers.
- The file-level include guard, license header, earlier register blocks, later GPIO blocks, and final `#endif` are outside this range.
- Bit-level semantics for all visible offsets require `dcn_1_0_sh_mask.h`; this offset chunk alone cannot identify field widths, write-one-to-clear bits, status-only bits, or reserved fields.
- Actual register sequencing requirements, polling loops, delays, and lock ordering live in consumer driver code and hardware documentation, not in this macro-only header slice.
