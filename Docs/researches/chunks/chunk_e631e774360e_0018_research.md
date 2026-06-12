# Chunk Research: chunk_e631e774360e_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Line range: `41925-44306`

## Scope

This chunk is a middle slice of the generated DCN 3.0.2 ASIC register shift/mask header. It defines C preprocessor constants for display hardware register fields, not executable code. The range starts inside the `DP4_DP_MSE_SAT2` field set, showing only the final two masks for that register, and ends inside the `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS` field set before the last interrupt-enable masks for that register.

The visible content is organized as register comments and `addressBlock` comments followed by paired field macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the bitfield least-significant-bit position.
- `<REGISTER>__<FIELD>_MASK` gives the bitfield mask value.

Within the requested lines there are 2,177 visible `#define` lines: 1,090 shift definitions and 1,087 mask definitions. The mismatch is caused by partial chunk boundaries and one visible debug register field whose mask is not present in this range.

## APIs And Data Defined

The chunk exports preprocessor macros consumed by AMDGPU display code and generated register tables. No functions, structs, enums, storage objects, or callable APIs are declared here.

The first section completes and extends the `DP4_*` DisplayPort field family:

- MST/MSE slot allocation and status fields: `DP4_DP_MSE_SAT_UPDATE`, `DP4_DP_MSE_LINK_TIMING`, `DP4_DP_MSE_MISC_CNTL`, and `DP4_DP_MSE_SAT0_STATUS` through `DP4_DP_MSE_SAT2_STATUS`.
- Main stream attribute timing: `DP4_DP_MSA_TIMING_PARAM1` through `DP4_DP_MSA_TIMING_PARAM4`.
- MSO/DSC controls: `DP4_DP_MSO_CNTL`, `DP4_DP_MSO_CNTL1`, `DP4_DP_DSC_CNTL`, `DP4_DP_DSC_BYTES_PER_PIXEL`.
- Secondary packet controls: `DP4_DP_SEC_CNTL2` through `DP4_DP_SEC_CNTL7`, `DP4_DP_SEC_METADATA_TRANSMISSION`, and `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL`.
- Double-buffer and low-power/link controls: `DP4_DP_DB_CNTL`, `DP4_DP_MSA_VBID_MISC`, `DP4_DP_ALPM_CNTL`, and `DP4_DP_GSP_EN_DB_STATUS`.

The `dce_dc_dcio_dcio_dispdec` address block defines DCIO-level clock and link macros:

- Generic clock output controls: `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, and `DC_REF_CLK_CNTL`.
- Repeated UNIPHY link and channel crossbar controls for instances A through E.
- DCIO write-command delay, pin straps, LVTMA power sequencing, backlight PWM control, GSL/genlock and swaplock pad controls, and soft-reset bits.

The `dce_dc_dcio_dcio_chip_dispdec` address block defines GPIO, DDC/AUX, HPD, genlock, power sequence, and pad-strength bitfields:

- Generic GPIO mask/value/enable/output registers.
- DDC1 through DDC5 and DDCVGA mask, input, enable, and output registers.
- Genlock/swaplock, HPD, and power-sequence GPIO field groups.
- Pad strength, AUX PHY control, TX enable, RX enable, pull-up, AUX tuning/control, I2C mode/voltage enables, and `AUXI2C_PAD_ALL_PWR_OK` status bits.

The final major area covers DSC compressor instance 0 and the beginning of instance 1:

- `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*` define DSC0 top-level clock/debug, input interface, compressor configuration, status, interrupt status/enable, PPS payload fields, memory power, error/statistic counters, rate-buffer fullness levels, and debug bus rotation.
- `DC_PERFMON19_*` defines DSC0-related performance monitor counter selection, counter state, control, interrupt status/acknowledge, and counter value fields.
- `DSC_TOP1_*`, `DSCCIF1_*`, and the start of `DSCC1_*` mirror the DSC1 top/input/compressor control surface through most of `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants only.

The implicit consumer flow is:

1. Driver code selects a hardware block instance such as `DP4`, `UNIPHYA`, `DC_GPIO_DDC3`, `DSCC0`, or `DSCC1`.
2. It pairs register address definitions from sibling generated headers with the shift/mask macros defined here.
3. Register helper macros or generated tables use the mask and shift to compose writes or extract fields from memory-mapped register reads.
4. Hardware state is then changed or observed in the display engine: DisplayPort stream setup, secondary packet scheduling, AUX/DDC/HPD GPIO routing, UNIPHY link setup, backlight/power sequencing, DSC configuration, or perfmon measurement.

This header performs no branching, I/O, validation, locking, or register access by itself.

## State And Data Effects

The macros have no storage and do not mutate state directly. They describe hardware bit layouts used by code outside this chunk.

The state represented by the constants includes:

- DisplayPort DP4 timing, MST/MSE/MSO/DSC, secondary packet, metadata, VBID, ALPM, and double-buffer state.
- DCIO clock-output selection, UNIPHY link/crossbar routing, LVTMA power sequencing, PWM backlight timing, pad controls, and reset controls.
- GPIO and physical connector state for DDC, AUX, HPD, genlock/swaplock, generic GPIOs, power sequence pins, pull-ups, receivers, and drive strength.
- DSC0 and DSC1 compressor configuration/status, PPS programming fields, rate-buffer interrupt reporting, memory power state, error counters, and performance monitor counters.

Correctness depends on each `_MASK` matching the field width and each `__SHIFT` matching the mask lsb. The header does not enforce that invariant with static checks.

## Dependencies

This chunk depends on the broader generated ASIC register ecosystem:

- File-level include guards, generation provenance, and earlier/later macro families are outside this requested range.
- Register address macros for these field definitions are in sibling DCN generated headers, not in this `_sh_mask.h` slice.
- AMD display code typically consumes these names through register-field table macros and low-level read/modify/write helpers.
- The macro names are hardware ABI-like identifiers. Downstream code relies on exact spelling, instance numbers, and repeated naming patterns across DCN generations.
- The authoritative source for the masks and shifts is the hardware register database or generator that emitted this file; it is not visible in this chunk.

## Risks And Invariants

- The chunk is not self-contained. It begins after the shift definitions for `DP4_DP_MSE_SAT2` and ends before all masks for `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS` are visible.
- Repeated instance blocks such as UNIPHY A-E, DDC1-DDC5, AUX1-AUX6, HPD1-HPD6, and DSC0/DSC1 look intentionally mechanical. Copying a value from the wrong instance or field width would compile but misprogram hardware.
- Several fields are write-one or status/acknowledge style controls, including packet send/pending/deadline bits, GPIO status inputs, DSC overflow/underflow bits, and perfmon interrupt acknowledgements. A wrong mask can clear or poll the wrong condition.
- DP4 secondary packet and metadata fields are timing-sensitive. Incorrect line-number, pending, active, or deadline fields could cause missed DisplayPort secondary data packets.
- GPIO/DDC/AUX/HPD fields touch physical connector behavior. Incorrect pad mode, polarity, pull-up, receiver, or power-enable constants could break display detection, AUX transactions, DDC/I2C access, or hotplug handling.
- DSC PPS, slice, rate-control, buffer fullness, and interrupt fields must align with the DSC hardware programming sequence. A bad mask/shift can produce link-visible compression failures without local compiler errors.
- The `L` suffix and 32-bit hexadecimal widths should be preserved because low-level register helpers may assume these constants behave as unsigned 32-bit masks in C expressions.

## Unresolved Cross-Chunk References

- Lines before 41925 contain the `DP4_DP_MSE_SAT2` register comment and its visible shift definitions plus earlier DP4 DisplayPort fields.
- The `DSC_TOP1_DSC_DEBUG_CONTROL__DSC_TEST_CLOCK_MUX_SEL_MASK` companion is not visible after its shift line in this range, so the DSC1 debug field is incomplete locally.
- Lines after 44306 continue `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS`, including the remaining rate-control-buffer-model interrupt-enable masks and the rest of the DSC1 PPS/configuration field family.
- Corresponding register address definitions and generated register tables are outside this chunk and must be consulted to map these field macros to MMIO offsets.
- The consuming AMDGPU DCN code that sequences DP4, DCIO/GPIO/AUX/HPD, DSC, and perfmon programming is outside this chunk.
- The hardware register specification or generator inputs needed to independently prove mask/shift correctness are not included in this source range.
