# Chunk Research: chunk_c81003cf503a_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 39906-42419

## Scope And Role

This chunk is part of a generated AMD DCN 4.1.0 register shift/mask header. It exports C preprocessor constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` for register-field packing/unpacking in the AMD display driver. There are no functions, structs, runtime branches, or direct hardware accesses in this range; the runtime behavior is created by downstream code that includes this header and feeds these constants into register helper macros.

The chunk contains 2,096 `#define` entries. The visible groups cover late UNIPHY link/channel crossbar fields, DCIO chip GPIO/DDC/AUX/HPD/audio pad controls, UNIPHY reserved macro-control windows for instances 0-3, panel power sequencing and backlight PWM fields, DSCC0 display stream compressor fields, and the first field of DSCCIF0 configuration.

## Exported API Surface

The exported API is macro-only:

- `UNIPHYB_CHANNEL_XBAR_CNTL` partial fields at the chunk start, followed by complete `UNIPHYC` through `UNIPHYG` `LINK_CNTL` and `CHANNEL_XBAR_CNTL` shift/mask pairs. These define lane inversion, xbar source selection, and DOUT PHY channel enable bits.
- DCIO miscellaneous fields: `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, `CC_DC_MISC_STRAPS`, `DCIO_SPARE`, `INTERCEPT_STATE`, pattern generator controls, BL PWM frame-start display select, GSL/genlock/swaplock pad controls, debug output control, and `DCIO_SOFT_RESET`.
- Address block `dcn_dcec_dcio_dcio_chip_dispdec`: GPIO register fields for generic GPIOs, DDC1-DDC6 and DDCVGA pads, sync/genlock/swaplock, HPD1-HPD6, drive strength, TX impedance, RX enable, pull-up enable, AUX tuning/control, I2S/SPDIF audio pins, and AUX/I2C pad power-good status.
- Address blocks `dcn_dcec_dcio_dcio_uniphy{0,1,2,3}_dispdec`: repeated `DCIO_UNIPHYn_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, each exposing a full 32-bit `UNIPHY_MACRO_CNTL_RESERVED` field with shift `0x0` and mask `0xFFFFFFFFL`.
- Address block `dcn_dcec_pwrseq0_dispdec_pwrseq_dispdec`: panel/backlight power sequencing fields including GPIO enables, GPIO electrical controls, panel sequence control/state/delays/reference dividers, `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, group lock/update fields, debug selection, and spare bits.
- Address block `dcn_dcec_dsc0_dispdec_dscc_dispdec`: DSCC0 compressor controls, status, interrupt enable/status/clear fields, PPS config fields `DSCC0_DSCC_PPS_CONFIG0` through `CONFIG22`, memory power controls, squared/max error counters, output/rate buffer maximum fullness levels, and test/debug index/data fields.
- Address block `dcn_dcec_dsc0_dispdec_dsccif_dispdec`: starts `DSCCIF0_DSCCIF_CONFIG0` but only includes `INPUT_PIXEL_FORMAT__SHIFT` before the line range ends.

The macros are intended to be combined with companion register-offset macros from `dcn_4_1_0_offset.h` and register helper APIs such as `REG_SET`, `REG_GET`, `FD_MASK`, `FD_SHIFT`, and block-specific `*_SF` list macros.

## Control Flow

There is no local control flow. The only ordering is declarative:

- Register comments group a run of shift definitions followed by corresponding mask definitions.
- Address block comments mark hardware register namespaces.
- Repeated register families follow predictable instance ordering, for example DDC1-DDC6, AUX1-AUX6, UNIPHY0-UNIPHY3 reserved windows, and DSCC PPS config numbers.

Downstream control flow is indirect. For example, GPIO code includes this header and uses masks in `switch` cases to translate offsets and masks to logical GPIO IDs. DSC resource code initializes `dcn401_dsc_shift` and `dcn401_dsc_mask` tables by expanding `DSC_REG_LIST_SH_MASK_DCN401(__SHIFT)` and `DSC_REG_LIST_SH_MASK_DCN401(_MASK)`, whose fields correspond to DSCC macros in this chunk.

## State And Data Model

This chunk defines static constants only. It introduces no mutable state. The constants encode register field layout:

- `__SHIFT` values give least-significant bit positions.
- `_MASK` values give the full field bitmask, usually 32-bit `L` suffixed hexadecimal constants.
- Single-bit fields use one-bit masks; multi-bit fields use packed masks such as `0x000003FFL`, `0xFFFF0000L`, or `0xFC000000L`.
- Reserved UNIPHY macro-control fields are full-register fields, so any consumer must know the hardware meaning from outside this header.

State affected by consumers includes hardware GPIO pad configuration, DDC/AUX electrical setup, HPD detection, panel power sequencing, backlight PWM timing, DSCC compression PPS programming, interrupt status/clear handling, memory power controls, and debug bus selection.

## Dependencies And Consumers

Visible dependencies are textual and compile-time:

- Companion offset/base macros are required from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this header only supplies shifts and masks.
- AMD display register helper macros depend on exact macro names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c` includes this header and directly matches GPIO/DDC/HPD masks such as `DC_GPIO_DDC1_A__DC_GPIO_DDC1DATA_A_MASK` and `DC_GPIO_HPD_A__DC_GPIO_HPD1_A_MASK`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c` includes this header for HPD and DDC register construction; its DDC register tables include `phy_aux_cntl` and `dc_gpio_aux_ctrl_5` slots that align with AUX/DDC fields in this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` builds `dsc_shift` and `dsc_mask` using `DSC_REG_LIST_SH_MASK_DCN401`, and `sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn401/dcn401_dsc.h` maps many `DSCC0_DSCC_*` fields in this chunk into `dcn401_dsc_shift`/`dcn401_dsc_mask`.

## Risks

- The chunk begins mid-register at `UNIPHYB_CHANNEL_XBAR_CNTL`: `UNIPHY_CHANNEL0_XBAR_SOURCE__SHIFT` is in the previous chunk, while the remaining shifts/masks are here. Any per-register summary or generator validation must merge across chunks.
- The chunk ends mid-register at `DSCCIF0_DSCCIF_CONFIG0`: only `INPUT_PIXEL_FORMAT__SHIFT` is present here; `BITS_PER_COMPONENT`, `DOUBLE_BUFFER_REG_UPDATE_PENDING`, and all masks continue in the next chunk.
- Generated register headers are brittle: a wrong mask, shift, suffix, or register-field spelling compiles into incorrect MMIO programming. There is no local type checking that a mask and shift belong to the same field.
- Several hardware families are repeated with near-identical bit layouts. Copy/paste or generation errors can be hard to spot, especially where available logical ports differ from the maximum hardware macro set. For example, the GPIO translation code currently comments out some DDC5 paths even though DDC5/DDC6 masks exist in this chunk.
- Full-register reserved macros expose `0xFFFFFFFFL` fields without semantic detail. Writes through these names would rely on external hardware documentation and may affect undocumented state.
- Interrupt status registers include both occurred and clear bits for DSCC output buffer overflow/underflow and end-of-frame-not-reached conditions. Consumers must preserve write-one-to-clear semantics if applicable; this header does not encode access policy.
- Panel power sequencing and backlight PWM fields control external display power timing. Incorrect shifts/masks can cause display bring-up, blanking, or power sequencing regressions that unit tests are unlikely to catch.

## Unresolved Cross-Chunk References

- Previous chunk must complete `UNIPHYB_CHANNEL_XBAR_CNTL` by providing `UNIPHY_CHANNEL0_XBAR_SOURCE__SHIFT` and likely the preceding `UNIPHYB_LINK_CNTL` group context.
- Earlier chunks likely define address-block headers and related UNIPHYA/UNIPHYB fields that establish the full UNIPHY macro pattern.
- Next chunk must complete `DSCCIF0_DSCCIF_CONFIG0` and then cover `DSC_TOP0_*` plus later DSCC/DSC instances. Without it, DSCCIF0's complete field/mask contract is incomplete.
- The whole-file merge should connect DSCC0 fields here with later DSCC1/DSCC2/DSCC3 equivalents, because downstream `dcn401_dsc` code allocates four DSC register instances.
- The whole-file merge should connect GPIO/DDC/AUX macros here with earlier or later offset definitions and the per-block register-list macros used by GPIO, HPD, DDC, and DSC components.
