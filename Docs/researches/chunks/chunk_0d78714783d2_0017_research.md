# Chunk Research: chunk_0d78714783d2_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`  
Line range: `35451-37671`

## Scope

This chunk is generated register metadata for AMD DCN 3.5.0 display hardware. It defines C preprocessor constants for register bit shifts and masks; it does not define functions, structs, enums, or runtime data.

The range starts inside the `DC_GPIO_AUX_CTRL_1` mask list and then covers complete macro groups for:

- DC GPIO/AUX/DDC/HPD pad control: `DC_GPIO_AUX_CTRL_2`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_AUX_CTRL_3`, `DC_GPIO_AUX_CTRL_4`, `DC_GPIO_AUX_CTRL_5`, and `AUXI2C_PAD_ALL_PWR_OK`.
- Full-width reserved UNIPHY macro control registers for `DCIO_UNIPHY1` through `DCIO_UNIPHY4`, each `RESERVED0` through `RESERVED57`.
- Panel power sequencing and backlight PWM fields for `PWRSEQ0` and `PWRSEQ1`.
- Display Stream Compression top/interface/core field maps for `DSC_TOP0..2`, `DSCCIF0..2`, and `DSCC0..2`.
- DC performance monitor field maps for `DC_PERFMON17`, `DC_PERFMON18`, and the first `DC_PERFMON19_PERFCOUNTER_CNTL` register.

## APIs And Macro Surface

There is no callable API in this chunk. The exposed surface is a set of `#define` names consumed by AMDGPU display code and helper macros.

The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in register-value position.

The companion register-address names are not in this file; they live in `dcn_3_5_0_offset.h` as `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`. Examples visible from that paired offset header include `regDC_GPIO_AUX_CTRL_2`, `regPWRSEQ0_PANEL_PWRSEQ_CNTL`, `regDSCC0_DSCC_CONFIG0`, and `regDC_PERFMON19_PERFCOUNTER_CNTL`.

Important macro families in this chunk:

- GPIO/AUX pad fields configure HPD fall slew/spike filtering, HPD comparator selection, generic GPIO receiver enables, GPIO pullups, AUX DP/DN swap, AUX hysteresis tuning, AUX VOD tuning, DDC I2C mode, DDC 1.2V enable, and per-pad I2C control.
- UNIPHY reserved fields map each reserved register as one full 32-bit `UNIPHY_MACRO_CNTL_RESERVED` field with shift `0x0` and mask `0xFFFFFFFFL`.
- PWRSEQ fields cover GPIO power-sequence enable/control/mask/output, panel target and observed states, delay counters, reference divisors, backlight PWM enable/debug/lock/period fields, and spare register bits.
- DSC/DSCC fields cover DSC top control, DSCCIF slice/interface configuration, DSCC slice counts, interrupt status/control fields, PPS configuration payload fields, memory power control, error counters, maximum absolute errors, and rate-buffer fullness counters.
- PERFMON fields cover performance-counter event selection, counted-value type, hardware stop/count-off controls, counter state selection, C-value interrupt/misc fields, and counter low/high value fields.

## Control Flow

There is no local control flow. These constants participate in control flow only when included by C sources that perform register programming or field extraction.

The usual downstream pattern is indirect: code includes `dcn_3_5_0_offset.h`, includes this shift/mask header, then uses register helpers from `reg_helper.h` or display block-specific register lists to compose MMIO writes and reads. A field write normally combines the register address from the offset header with the matching `__SHIFT` and `_MASK` constants from this header.

The hardware-visible flows represented by the fields are:

- AUX/DDC/HPD pad setup before link detection, AUX transactions, or I2C-over-DDC access.
- Panel power and backlight sequencing through `PWRSEQ0` and `PWRSEQ1`.
- DSC encoder setup and PPS programming for up to three DSCC instances.
- Performance monitor selection and sampling through `DC_PERFMON17`, `DC_PERFMON18`, and the beginning of `DC_PERFMON19`.

## State And Invariants

The file itself has no mutable state. The state described by the constants is in DCN hardware registers.

Key invariants visible in this chunk:

- Every complete field group pairs each `__SHIFT` define with a matching `_MASK` define for the same register and field.
- Register fields must remain aligned with their paired `dcn_3_5_0_offset.h` register addresses and base indices.
- Repeated hardware instances use nearly identical layouts: `PWRSEQ0` and `PWRSEQ1` mirror each other; `DSC_TOP0..2`, `DSCCIF0..2`, and `DSCC0..2` mirror each other; `DC_PERFMON17` and `DC_PERFMON18` mirror each other.
- DSCC PPS fields are packed according to Display Stream Compression PPS layout expectations: bpp increments, slice dimensions, initial delays, RC model values, RC buffer thresholds, and range QP/BPG fields occupy fixed bit positions.
- Full-register counters and error accumulators use `0xFFFFFFFFL` masks; mixed fields such as max absolute error split lower and upper 16-bit lanes.
- Some DSCC configuration fields are not complete in this generated header. Nearby DCN resource files locally define `DSCC0_DSCC_CONFIG0__ICH_RESET_AT_END_OF_LINE__SHIFT` and `_MASK`, indicating at least one missing or manually supplied field outside this header chunk.

## Dependencies

Visible and implied dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h` for the matching register addresses and base indices.
- `reg_helper.h` and AMD display register helper macros that consume `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names.
- DCN 3.5 display resource and block initialization code, including files that include this header such as `dcn35_resource.c`, `irq_service_dcn35.c`, and `dmub_dcn35.c`.
- Panel control, AUX/I2C, link encoder, DSC, IRQ, and performance-monitor code paths that program the represented hardware blocks.
- Hardware register specifications or generator inputs for DCN 3.5.0; this chunk appears generated and is not self-validating.

## Risks

- A wrong shift or mask silently programs the wrong hardware bits. In this range that could affect HPD detection, DDC/AUX communication, panel power sequencing, backlight PWM, DSC stream compression, or performance counter reporting.
- The repeated DSCC and PWRSEQ instance layouts make copy-generation errors hard to spot by review; one instance may differ unintentionally from its siblings.
- The chunk begins and ends in the middle of larger logical areas, so local inspection cannot confirm complete register-family coverage.
- Reserved UNIPHY macros expose full 32-bit masks. Treating reserved registers as ordinary writable fields risks programming undocumented hardware state if a consumer misuses them.
- DSC PPS fields are dense and externally specified. Any field-width mismatch can create malformed PPS programming while still compiling cleanly.
- Locally defined missing DSCC fields in `dcn35_resource.c` suggest the generated header may be incomplete for some driver expectations; future generated-header refreshes could collide with those local definitions.

## Unresolved Cross-Chunk References

- `DC_GPIO_AUX_CTRL_1` starts before this chunk at line `35411`; this chunk only contains its final four comparator-selection masks.
- `DC_PERFMON19_PERFCOUNTER_CNTL` starts at line `37650` and completes within this chunk, but the next `DC_PERFMON19` registers (`CNTL2`, `STATE`, and later PERFMON fields) continue after line `37671`.
- Earlier and later portions of `dcn_3_5_0_sh_mask.h` are needed to verify complete coverage of the DC GPIO, DCIO, PWRSEQ, DSCC, and PERFMON register families.
- The matching `reg*` address definitions are outside this source file in `dcn_3_5_0_offset.h`; this chunk cannot validate address/mask pairing by itself.
- Runtime usage is outside this header, mainly in DCN 3.5 display resource, IRQ, AUX/I2C, panel, DSC, DMUB, and register-helper code paths.
