# Chunk Research: chunk_bec1e56f0f52_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 10482-13115

## Scope and Role

This chunk is a generated-style hardware register offset header slice for AMD DCN 1.0 display hardware. It does not define executable code, structs, enums, or callable APIs. Its exported interface is a large set of C preprocessor constants consumed by display driver code to compute MMIO register addresses and indexed-register selectors.

Within this line range there are 2,405 `#define` entries:

- 1,304 offset or indexed-register constants.
- 1,101 matching `_BASE_IDX` constants for MMIO register address calculation.

The constants in this chunk cover DCIO GPIO, DAC, UNIPHY, COMBOPHY, ZCAL, VGA indexed registers, and Azalia/HD-audio endpoint indexed registers.

## Public API Surface

The visible API consists of macro names and numeric values. Consumers include this header together with `dcn_1_0_sh_mask.h` and SoC base-address headers, then use local helper macros such as:

- `BASE(mmREG_BASE_IDX) + mmREG` for MMIO registers.
- `REG(name)` and `REGI(name, block, id)` in GPIO and resource code.
- `SR`, `SRI`, and similar initializer macros in DCN resource tables.
- `ix...` constants as indexed-register addresses where the access path is not a direct `mm...` MMIO offset.

Representative visible macro families:

- `mmDC_GPIO_*`: GPIO register offsets for generic GPIO, DVO data, DDC1-DDC6, DDCVGA, SYNCA, GENLK, HPD, PWRSEQ, I2C pad, I2S/SPDIF, AUX control, RX enable, and pullup enable.
- `mmDAC_MACRO_CNTL_RESERVED*`: DAC reserved macro-control offsets.
- `mmDCIO_UNIPHY{0..3}_UNIPHY_MACRO_CNTL_RESERVED{0..159}`: large reserved-control regions for four UNIPHY instances.
- `mmDC_COMBOPHYCMREGS{0..3}_*`: common COMBOPHY fuse, TX control, lane reset/power-management, ZCAL, margin/deemphasis, and RFU offsets.
- `mmDC_COMBOPHYTXREGS{0..3}_*LANE{0..3}`: per-lane TX command, global, margin/deemphasis, and RFU offsets.
- `mmDC_COMBOPHYPLLREGS{0..3}_*`: PLL frequency, bandwidth, calibration, loop, observe, DFT, VREG, and wrap-control offsets.
- `mmZCAL_*` and `mmCOMP_EN_*`: ZCAL and compensation-control offsets.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: VGA sequencer, CRT controller, graphics, and attribute indexed-register selectors.
- `ixAZALIA_*`: Azalia codec converter, pin-control, descriptor, sink-info, CRC, and input endpoint indexed-register selectors.

## Address Blocks in This Chunk

The chunk starts in the middle of the previous address block. Lines 10482-10626 continue `dce_dc_dcio_dcio_chip_dispdec` content visible just before the requested range, beginning at `mmDC_GPIO_GENERIC_A_BASE_IDX` and ending at `mmDC_GPIO_PULLUPEN_BASE_IDX`.

Address blocks fully or partly visible in the requested range:

- `dce_dc_dcio_dcio_dac_dispdec`, base `0x0`: DAC reserved macro-control offsets.
- `dce_dc_dcio_dcio_uniphy0_dispdec`, base `0x0`: UNIPHY0 reserved macro-control offsets.
- `dce_dc_combophy_dc_combophycmregs0_dispdec`, base `0x0`: COMBOPHY common registers for instance 0.
- `dce_dc_combophy_dc_combophytxregs0_dispdec`, base `0x0`: COMBOPHY TX lane registers for instance 0.
- `dce_dc_combophy_dc_combophypllregs0_dispdec`, base `0x0`: COMBOPHY PLL registers for instance 0.
- The same UNIPHY/COMBOPHY common/TX/PLL pattern repeats for instance 1 at base `0x360`, instance 2 at base `0x6c0`, and instance 3 at base `0xa20`.
- `dce_dc_dcio_dcio_zcal_dispdec`, base `0x0`: ZCAL reserved macro-control offsets.
- `dce_dc_zcal_dc_zcalregs_dispdec`, base `0x0`: compensation-enable and fuse offsets.
- `vga_vgaseqind`, `vga_vgacrtind`, `vga_vgagrphind`, and `vga_vgaattrind`, base `0x0`: VGA indexed-register selectors.
- `azendpoint_f2codecind`, base `0x0`: Azalia output converter and pin-control indexed registers.
- `azendpoint_descriptorind`, base `0x0`: audio descriptor indexed registers.
- `azendpoint_sinkinfoind`, base `0x0`: sink manufacturer/product/description indexed registers.
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind`, base `0x0`: per-channel CRC result indexed registers.
- `azinputendpoint_f2codecind`, base `0x0`: input converter and input pin-control indexed registers. This block continues beyond line 13115.

## Control Flow

There is no runtime control flow in this chunk. All behavior is compile-time macro substitution.

The practical control flow appears in consumers:

- GPIO translation code switches on computed offsets such as `REG(DC_GPIO_DDC1_A)` or `REG(DC_GPIO_HPD_A)` to map MMIO offsets and bit masks to logical GPIO IDs.
- GPIO factory code builds static DDC, HPD, and generic GPIO register tables from these offsets.
- DCN resource construction code uses the offset constants to initialize hardware block register tables.

Those consumers rely on this header being self-consistent: each `mm...` offset used with `REG` must have a matching `mm..._BASE_IDX`, and bitfield names must match the companion shift/mask header.

## State Model

This chunk carries no mutable software state. Its constants describe hardware state locations.

Important state encoded by the constants:

- GPIO line state/control registers use suffixes such as `_MASK`, `_A`, `_EN`, and `_Y`, corresponding to mask/control, asserted/input/output-control style views used by GPIO helpers.
- Multiple DDC lines and HPD lines are represented as separate fixed offsets.
- Four physical link/PHY instances are represented by repeated UNIPHY and COMBOPHY instance prefixes with base-address comments stepping by `0x360`.
- COMBOPHY TX state is per lane through `LANE0` through `LANE3` variants.
- VGA and Azalia sections use `ix` selectors, implying state is reached through indexed register mechanisms rather than direct MMIO constants.

## Dependencies

Direct local dependency context:

- The header guard and copyright are outside this chunk at the top of the file.
- Companion field definitions are in `dcn_1_0_sh_mask.h`; offsets alone are insufficient for read/modify/write bitfield operations.
- Consumers combine `_BASE_IDX` values with SoC segment-base macros from headers such as `soc15_hw_ip.h` and `vega10_ip_offset.h`.

Observed include consumers in the AMD display tree include:

- `display/dc/gpio/dcn10/hw_factory_dcn10.c`
- `display/dc/gpio/dcn10/hw_translate_dcn10.c`
- `display/dc/gpio/dcn20/hw_translate_dcn20.c`
- `display/dc/resource/dcn10/dcn10_resource.c`
- `display/dc/irq/dcn10/irq_service_dcn10.c`

This chunk also mirrors naming and value patterns found in other generated ASIC register headers for later DCN/DCE versions, so accidental edits may break shared macro-table assumptions even when direct textual references are hard to grep.

## Risks

- Register offset drift is high impact. Any wrong numeric value can send the driver to the wrong hardware register while still compiling cleanly.
- `_BASE_IDX` constants are part of the address calculation contract. Missing or incorrect `_BASE_IDX` values can miscompute the absolute MMIO address even when the offset value is correct.
- This chunk begins and ends mid-address-block context. A merger must preserve continuity with the previous GPIO block and the following Azalia input endpoint block.
- Many UNIPHY and COMBOPHY symbols are reserved or RFU-style names. They may be generated from hardware descriptions and should not be renamed for readability; consumers or out-of-tree diagnostics may still depend on exact names.
- Repeated instance patterns make copy/paste or generation mistakes difficult to spot. Instance 0/1/2/3 blocks should be validated as patterned offsets rather than reviewed as unrelated constants.
- `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` share the same visible value `0x3776`; this may be intentional aliasing, but a merge report should flag it as an alias rather than assuming uniqueness.
- The many blank `// base address: 0x0` entries between the VGA and Azalia sections appear to represent empty generated address blocks. Removing them may not affect compilation but would lose generator/source-map context.

## Unresolved Cross-Chunk References

- The first visible line is `mmDC_GPIO_GENERIC_A_BASE_IDX`; its paired `mmDC_GPIO_GENERIC_A` definition and the `dce_dc_dcio_dcio_chip_dispdec` address-block marker are in the previous chunk.
- The `azinputendpoint_f2codecind` block starts at line 13100 and continues beyond line 13115, so the full input endpoint pin-control/register surface must be completed by the next chunk.
- The file-level report should reconcile this chunk with the top-level header guard and any trailing `#endif` outside this range.
- Field-level semantics for the registers named here require the companion `dcn_1_0_sh_mask.h`; this chunk only provides offsets and indexed selectors.
- Runtime use should be reconciled with macro-list headers such as GPIO/DDC/HPD register-list definitions and DCN resource tables, because those consumers build concrete register tables indirectly through preprocessor expansion.
