# Chunk Research: chunk_204b05e28d01_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 44573-47071

## Scope

This chunk is a generated-style slice of the DCN 3.6 register shift/mask header. It defines preprocessor constants for bit positions and bit masks in display GPIO, UNIPHY reserved control, panel power sequencing, Display Stream Compression (DSC/DSCC), DSCCIF, DSC top, and DSC performance-monitor registers.

There are no functions, structs, enums, storage objects, inline helpers, conditionals, or executable statements in this range. The visible API is entirely macro definitions consumed by AMDGPU display code through register helper macros.

The requested range contains 2,094 `#define` lines: 1,044 `__SHIFT` macros and 1,050 `_MASK` macros. The imbalance is caused by chunk boundaries and by fields whose register definitions are split across adjacent chunks.

## APIs And Data Defined

The macros follow the generated field naming contract:

- `<REGISTER>__<FIELD>__SHIFT`: zero-based bit offset of a field inside a 32-bit hardware register.
- `<REGISTER>__<FIELD>_MASK`: 32-bit mask for that field, with constants written as `L` suffixed hexadecimal values.

Major register groups visible in this chunk:

- Tail of `DC_GPIO_GENLK_MASK`, followed by complete `DC_GPIO_GENLK_A`, `DC_GPIO_GENLK_EN`, and `DC_GPIO_GENLK_Y` fields for genlock clock, genlock vsync, and swaplock A/B pins.
- `DC_GPIO_HPD_MASK`, `DC_GPIO_HPD_A`, `DC_GPIO_HPD_EN`, and `DC_GPIO_HPD_Y` fields for HPD1-HPD6 pad mask, pull-down disable, receive state, output value, enable, Schmitt/input conditioning, spare bits, and HPD select bits.
- GPIO drive and pad controls: `DC_GPIO_DRIVE_STRENGTH_S0`, `DC_GPIO_DRIVE_STRENGTH_S1`, `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, `DC_GPIO_DRIVE_TXIMPSEL`, `DC_GPIO_TX12_EN`, `DC_GPIO_RXEN`, and `DC_GPIO_PULLUPEN`.
- `DC_GPIO_PWRSEQ0_EN` and `DC_GPIO_PWRSEQ1_EN` fields that bind backlight and panel power-sequence GPIO behavior to OTG vsync or generic GPIO sources.
- AUX and pad-power controls: `DC_GPIO_AUX_CTRL_0` through `DC_GPIO_AUX_CTRL_5` and `AUXI2C_PAD_ALL_PWR_OK`.
- Address blocks `dce_dc_dcio_dcio_uniphy1_dispdec` through `dce_dc_dcio_dcio_uniphy4_dispdec`, each defining `DCIO_UNIPHY<n>_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` as full-width `UNIPHY_MACRO_CNTL_RESERVED` fields.
- Address blocks `dce_dc_pwrseq0_dispdec_pwrseq_dispdec` and `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`, defining power-sequencer GPIO enable/control/mask/value, panel power sequence control/state/delay/ref-divider, backlight PWM control/period/lock, and spare fields for two PWRSEQ instances.
- Address block `dce_dc_dsc0_dispdec_dscc_dispdec`, covering `DSCC0_DSCC_CONFIG0/1`, status, interrupt control/status, PPS config registers 0-22, memory power control, squared-error counters, max absolute-error counters, rate-buffer fullness registers, rate-control-buffer fullness registers, and test debug bus rotation.
- Address block `dce_dc_dsc0_dispdec_dsccif_dispdec`, defining `DSCCIF0_DSCCIF_CONFIG0/1`.
- Address block `dce_dc_dsc0_dispdec_dsc_top_dispdec`, defining `DSC_TOP0_DSC_TOP_CONTROL` and `DSC_TOP0_DSC_DEBUG_CONTROL`.
- Address block `dce_dc_dsc0_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON19_*` counter, control, state, capture, and value fields.
- Start of address block `dce_dc_dsc1_dispdec_dscc_dispdec`, covering `DSCC1_DSCC_CONFIG0/1`, status, interrupt control/status, PPS config registers 0-22, and the beginning of `DSCC1_DSCC_MEM_POWER_CONTROL`.

The DSCC PPS fields expose DSC picture parameter state such as DSC version, PPS identifier, line buffer depth, bits per component/pixel, RGB and native 4:2:0/4:2:2 modes, chunk size, picture and slice dimensions, initial transmit/decode delays, rate-control model parameters, rate-control buffer thresholds, and range min/max QP plus BPG offsets.

## Control Flow

There is no runtime control flow in this chunk. There is also no local preprocessor branching. The only sequencing is the generated register-database order:

1. Finish an already-open GPIO genlock mask block.
2. Define GPIO genlock, HPD, drive-strength, pad-strength, power-sequence, AUX, RX-enable, and pull-up-enable field macros.
3. Define full-width reserved-field macros for UNIPHY instances 1-4.
4. Define panel/backlight power-sequencer fields for PWRSEQ0 and PWRSEQ1.
5. Define DSC compressor block 0 fields, including DSCC, DSCCIF, DSC top, and perfmon fields.
6. Begin DSC compressor block 1 fields and stop inside `DSCC1_DSCC_MEM_POWER_CONTROL`.

Runtime behavior is supplied by consumers that include this header and use the macros with offset macros from `dcn_3_6_0_offset.h`. For example, `dmub_dcn36.c` expands DCN35-style register and field lists into DMUB register offsets, masks, and shifts; `irq_service_dcn36.c` builds interrupt descriptors from register offsets and masks; and `dcn36_resource.c` initializes DCN36 hardware object register tables.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, synchronize, or mutate driver data.

The constants indirectly control hardware state when used by register helpers. Incorrect values in this chunk can cause consumers to set, clear, read, or acknowledge the wrong bits in:

- HPD and GPIO pad routing, receives, enables, pull-up/pull-down, and drive strength.
- Genlock and swaplock pad control.
- AUX pad control, TX impedance selection, RX enable, and AUX/I2C pad power-good handling.
- UNIPHY reserved control registers, which are full-register fields and therefore especially sensitive to accidental writes.
- Panel power sequence timing, power gating, backlight PWM, power-sequence state, and register locks.
- DSC/DSCC compressor enable/configuration, PPS programming, interrupt status/enables, memory power state, error counters, buffer fullness status, and debug/performance monitoring.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h` provides the matching `reg<REGISTER>` offsets and `_BASE_IDX` values. Example visible matches outside this chunk include `regDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0`, `regPWRSEQ0_PANEL_PWRSEQ_CNTL`, and `regDSCC1_DSCC_MEM_POWER_CONTROL`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and expands `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` into DMUB register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header and uses generated mask macros while building DCN36 IRQ source descriptors.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header and uses the generated macros through register-list expansion helpers such as `SR`, `SRI`, `SRI_ARR`, and related field macros.
- Register helper infrastructure such as `reg_helper.h` depends on the naming convention to concatenate register and field names into macro identifiers.
- The values are generated hardware metadata and must remain synchronized with DCN 3.6 silicon documentation, the companion offset header, and higher-level DCN object register lists.

## Risks And Invariants

- Boundary risk: the chunk starts in the middle of `DC_GPIO_GENLK_MASK`. Lines 44573-44580 contain only the tail mask definitions for swaplock A/B fields; the corresponding `__SHIFT` macros and earlier mask fields are before this chunk.
- Boundary risk: the chunk ends inside `DSCC1_DSCC_MEM_POWER_CONTROL`. Only `DSCC_DEFAULT_MEM_LOW_POWER_STATE__SHIFT` and `DSCC_MEM_PWR_FORCE__SHIFT` are visible at lines 47070-47071; the remaining shifts and all masks for that register are in the next chunk.
- Generated-header invariant: every field should generally have both a `__SHIFT` and a `_MASK`, but that pairing cannot be validated from this chunk alone because of split boundary registers.
- Register-name namespace is global after inclusion. Mixing incompatible ASIC-family shift/mask headers in one translation unit can create duplicate macro names or bind field macros to the wrong offset table.
- Full-width `0xFFFFFFFFL` reserved UNIPHY fields are risky because a consumer write using those masks can affect the entire register. Source comments do not document which reserved bits are safe to program.
- Many fields are repeated across instances (`PWRSEQ0/1`, `DSCC0/1`, `DCIO_UNIPHY1-4`). Generation or copy errors are difficult to spot because only instance numbers and base offsets differ.
- DSC PPS and rate-control fields have protocol-level meaning. A wrong shift or mask can produce invalid DSC parameters even when register access succeeds.
- Interrupt control/status fields in `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS` and `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS` combine status, acknowledge, and enable-style names. Consumer code must know whether a bit is read-only, write-one-to-clear, or enable; this header only gives positions and masks.
- Field widths must match the data types and range checks in higher-level code. This chunk does not encode signedness, units, reset defaults, legal values, or sequencing requirements.

## Unresolved Cross-Chunk References

- The start of `DC_GPIO_GENLK_MASK`, including `DC_GPIO_GENLK_CLK`, `DC_GPIO_GENLK_VSYNC`, and the shift definitions for visible swaplock mask fields, is before line 44573.
- Earlier GPIO DDC and VGA pad definitions precede this range and may be part of the same DCIO chip register block.
- The continuation of `DSCC1_DSCC_MEM_POWER_CONTROL`, plus subsequent DSCC1 error counter, buffer fullness, rate-control, and debug fields, follows line 47071.
- Additional DSC instances or later DSC-related address blocks, if present in this oversized file, are outside this chunk.
- Include guard, file-level license, generated provenance, earlier register blocks, later register blocks, and final `#endif` are outside this chunk.
- Actual register offsets and base indices are unresolved here and must be read from `dcn_3_6_0_offset.h`.
- Reset/default values are not present in this shift/mask slice; if they exist, they are likely in a companion default header or hardware register database.
- Runtime ordering, locking, polling, and register access semantics live in display driver consumers and hardware documentation, not in this macro-only slice.
