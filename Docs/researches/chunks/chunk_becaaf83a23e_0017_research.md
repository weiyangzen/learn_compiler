# Chunk Research: chunk_becaaf83a23e_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 39656-42105

## Scope

This chunk is a generated-style AMD DCN 1.0 register field mask/shift header slice. It begins inside the `DP6_DP_SEC_CNTL2` field list, covers the tail of DisplayPort 6 secondary-data controls, then spans DCIO display decoder, GPIO, DAC, and the start of UNIPHY0 reserved macro-control field definitions. It ends halfway through `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED157`, with only its shift macro visible in this chunk.

There are no functions, structs, enums, or executable statements here. The source surface is entirely `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Shape

The chunk exports C preprocessor constants used by AMD display register access helpers. The practical API contract is:

- For each hardware register field, a `__SHIFT` macro gives the low bit position.
- A paired `_MASK` macro gives the bit mask to isolate or update that field.
- Callers usually combine these definitions with register address macros from the matching `dcn_1_0_offset.h` header and helper macros such as `FD(reg__field)` or mask/shift table initializers in the AMD display code.

Major register groups visible in this line range include:

- `DP6_DP_SEC_CNTL2` through `DP6_DP_SEC_CNTL7`, `DP6_DP_DB_CNTL`, and `DP6_DP_MSA_VBID_MISC`: DisplayPort 6 secondary packet, double-buffer, MSA, and VBID fields.
- `DC_GENERICA`, `DC_GENERICB`, `DC_REF_CLK_CNTL`, and `DC_GPIO_DEBUG`: generic clock/debug selection fields under `dce_dc_dcio_dcio_dispdec`.
- `UNIPHYA` through `UNIPHYG` link and channel crossbar controls: repeated per-link lane inversion, pixel-valid reset, lane stagger, HPD mask, channel source, and link-enable fields.
- `LVTMA_*` and `BL_PWM_*`: panel power sequencing and backlight PWM control fields.
- `DCIO_*`: GSL pad controls, clock control, OTG external VSYNC, soft reset, DPHY selection, impedance calibration, DPCS interrupt, semaphores, USB-C flip enable selection, and related fields.
- `DC_GPIO_*`: large GPIO field sets for generic pins, DVO data, DDC1-DDC6, DDCVGA, SYNCA, GENLK, HPD, power sequence, pad strength, AUX, I2C pad, I2S/SPDIF, TX enable, RX enable, and pullup enable.
- `DAC_MACRO_CNTL_RESERVED0` through `RESERVED3`: full-width reserved DAC macro-control fields.
- `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through the first macro of `RESERVED157`: full-width reserved UNIPHY0 macro-control fields.

## Control Flow

There is no runtime control flow in this chunk. At compile time, including this header makes the macros available to code that performs register reads, writes, and field updates.

The downstream control flow is supplied by AMD display driver code. Typical use is:

1. A DCN 1.0 component includes `dcn/dcn_1_0_offset.h` and `dcn/dcn_1_0_sh_mask.h`.
2. Component-specific code builds register, shift, and mask tables or calls register helper macros.
3. The helper reads or writes a memory-mapped register address from the offset header.
4. The relevant field value is shifted by the `__SHIFT` constant and constrained by the `_MASK` constant from this header.

## State And Invariants

This chunk defines immutable compile-time metadata, not mutable state. Important invariants visible in the slice:

- Most field definitions occur in pairs: all field shifts for a register are listed first, followed by all field masks for that register.
- Repeated UNIPHY link groups `A` through `G` have the same field layout for `*_LINK_CNTL` and `*_CHANNEL_XBAR_CNTL`, which implies consumers may share logic across physical links while substituting register names.
- GPIO groups repeat a mask/input/output-enable/output-value pattern: `*_MASK`, `*_A`, `*_EN`, and `*_Y`, with additional strength/control registers for some pin families.
- Reserved DAC and UNIPHY0 macro-control registers expose a single full-width field named `*_RESERVED`, shifted by `0x0` and usually masked with `0xFFFFFFFFL`.
- The chunk transitions address blocks at line 39721 (`dce_dc_dcio_dcio_dispdec`), line 40486 (`dce_dc_dcio_dcio_chip_dispdec`), line 41617 (`dce_dc_dcio_dcio_dac_dispdec`), and line 41632 (`dce_dc_dcio_dcio_uniphy0_dispdec`).

## Dependencies

Direct dependencies are minimal because this is a header of preprocessor constants. The file-level guard and copyright/license text are outside the chunk.

Meaningful consumers and companion files include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`, which provides matching register addresses and base indices.
- DCN 1.0 display code such as `display/dc/irq/dcn10/irq_service_dcn10.c`, `display/dc/resource/dcn10/dcn10_resource.c`, and GPIO translator/factory code under `display/dc/gpio/dcn10` and `display/dc/gpio/dcn20`, which include this mask/shift header.
- AMD display register helper macros that expect `reg__field` mask/shift names to exist and be mechanically consistent.
- Hardware register specifications for DCN 1.0/DCIO, which are the source of truth for the bit positions and masks represented here.

## Risks And Edge Cases

- The chunk starts mid-register: only the final `DP6_DP_SEC_CNTL2` GSP7 pending/deadline/any-line/PPS masks are visible, while the corresponding shifts and earlier masks are in the previous chunk.
- The chunk ends mid-register: `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED157__...__SHIFT` is visible, but its paired `_MASK` macro is at line 42106 in the next chunk.
- Because consumers pair masks and shifts by macro name, a typo in either suffix, register prefix, or field name can create compile failures or incorrect bit programming.
- Many groups are repeated with only link or pin-number changes. Bulk edits or generated-regeneration diffs can silently transpose a field between links, DDC pins, HPD pins, or AUX controls.
- Full-width reserved fields (`0xFFFFFFFFL`) should not be treated as permission to write arbitrary values unless the corresponding hardware programming sequence explicitly allows it.
- Some literal constants use the `L` suffix and high-bit masks such as `0x80000000L`; portability depends on the kernel's expected integer model and existing register-helper casting behavior.
- GPIO, HPD, AUX, DDC, and power-sequencing fields affect physical display I/O behavior. Incorrect mask/shift values can cause hotplug detection, I2C/AUX transactions, panel power sequencing, or link training failures that are difficult to diagnose from software alone.

## Unresolved Cross-Chunk References

- The complete `DP6_DP_SEC_CNTL2` field list begins before line 39656, including the GSP7 send mask at line 39655 and the shifts for all `DP_SEC_GSP*` fields.
- The header guard, license, and earlier address blocks are outside this chunk.
- Matching register address definitions are in `dcn_1_0_offset.h`, not in this source chunk.
- Consumers that convert these macros into register field tables or direct read/write operations are outside this header slice.
- `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED157` is incomplete in this chunk; its `_MASK` macro and subsequent reserved UNIPHY0 entries continue after line 42105.
- Later chunks are needed to determine where the UNIPHY0 reserved block ends and whether additional UNIPHY, PHY, or DCIO address blocks follow.
