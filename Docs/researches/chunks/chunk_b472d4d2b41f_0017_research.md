# Chunk Research: chunk_b472d4d2b41f_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 35440-37660

## Scope

This chunk is a late generated-header slice for AMD DCN 3.5.1 register shift and mask definitions. It is compile-time register metadata only: there are no functions, structs, enums, storage definitions, or executable statements. The visible API is 2,218 `#define` constants: 1,106 `__SHIFT` macros and 1,112 `_MASK` macros.

The range starts in the middle of `DC_GPIO_AUX_CTRL_2`, after the first HPD fall-slew and spike-RC enable shift fields, and ends immediately after `DC_PERFMON19_PERFCOUNTER_CNTL2` masks. The higher-level register addresses are not in this header slice; consumers pair these field constants with `dcn_3_5_1_offset.h` and the display register helper macros.

## APIs And Data Defined

- The exported macro shape is `<REGISTER>__<FIELD>__SHIFT` for field bit positions and `<REGISTER>__<FIELD>_MASK` for the corresponding bit masks.
- Field values are packed into 32-bit MMIO register values by the AMD display helpers, typically through token-pasting macros such as `SF`, `SRI`, `DSC_SF`, `DDC_MASK_SH_LIST_DCN2`, and panel-control field lists.
- Full-width registers in this chunk use `0xFFFFFFFFL` masks with shift `0`, notably the `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` registers, DSC squared-error counters, and low counter/value registers.

Major register groups visible in this chunk:

- `DC_GPIO_AUX_CTRL_2`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_AUX_CTRL_3`, `DC_GPIO_AUX_CTRL_4`, and `DC_GPIO_AUX_CTRL_5`: HPD tuning fields, generic/HPD GPIO receive enable and pull-up enable bits, AUX termination/swap/hysteresis/control fields, AUX voltage-output tuning, DDC pad I2C-mode selection, DDC 1.2V enable bits, and DDC pad I2C control bits.
- `AUXI2C_PAD_ALL_PWR_OK`: per-pad power-good status bits for `DDC1` through `DDC6`.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, repeated for `DCIO_UNIPHY2`, `DCIO_UNIPHY3`, and `DCIO_UNIPHY4`: 58 full-register reserved/control words per UNIPHY instance, each represented as one full-width `UNIPHY_MACRO_CNTL_RESERVED` field.
- `PWRSEQ0_*` and `PWRSEQ1_*`: two panel power-sequencer instances. Each instance defines GPIO enable/control/mask/A/Y fields for `VARY_BL`, `DIGON`, and `BLON`; panel target, sync, digital-on, and backlight-on control/status fields; power-up/down delays; reference divisors; PWM duty/period/config fields; PWM group-lock/update-pending controls; and spare full-width registers.
- `DSC_TOP0_DSC_TOP_CONTROL`, `DSC_TOP1_DSC_TOP_CONTROL`, and `DSC_TOP2_DSC_TOP_CONTROL`: per-DSC clock enable and display/DSC clock root gate-disable fields.
- `DSCCIF0`, `DSCCIF1`, and `DSCCIF2` interface configuration: underflow recovery/status/interrupt enable, input pixel format, bits-per-component, double-buffer pending status, picture width, and picture height.
- `DSCC0`, `DSCC1`, and `DSCC2`: DSC compressor core fields for slice layout, rate-control buffer model size, double-buffer status, combined overflow/underflow interrupt control/status, PPS config words 0-22, memory power controls, compression error counters, max absolute error counters, and rate-buffer max-fullness levels. `DSCC0` also includes `DSCC_TEST_DEBUG_BUS_ROTATE` in this chunk.
- `DC_PERFMON17_*` and `DC_PERFMON18_*`: complete visible perfmon/perfcounter blocks containing event selection, counted-value selection, increment mode, hardware/run/interrupt controls, counter state lanes 0-7, perfmon state/report count, count-off interrupt fields, run-enable start/stop selects, interrupt status/ack bits, counter-value low/high fields, and read-select fields.
- `DC_PERFMON19_PERFCOUNTER_CNTL` and `DC_PERFMON19_PERFCOUNTER_CNTL2`: the beginning of the next perfmon instance, limited here to counter event/control and counted-value/stop/count-off select fields.

## Control Flow

This chunk has no direct runtime control flow. It influences control flow indirectly when DCN 3.5.1 display code includes the header and builds register tables:

1. DCN 3.5.1 implementation files include `dcn_3_5_1_offset.h` and this shift/mask header.
2. Resource, GPIO, DSC, panel, IRQ, and DMUB code expands token-pasting macros to bind symbolic register fields to these constants.
3. Register helpers clear masks, shift values, and issue MMIO reads/writes.
4. Hardware state then drives driver-side waits, interrupt handling, enable sequencing, and status polling.

Notable runtime flows enabled by these macros include DDC/AUX pad mode setup, panel power and backlight sequencing, DSC encoder programming from a DSC PPS model, DSC memory-power and error-status observation, and perfmon counter programming/readback.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Consumer writes can affect physical display I/O: HPD pad tuning, GPIO receive/pull-up behavior, AUX/DDC electrical mode and voltage controls, panel power sequencing, backlight PWM duty/period, DSC clocks, DSC compression parameters, DSC memory power, and perfmon operation.
- Consumer reads use these masks to observe hardware state: panel power-sequence target/done/state bits, GPIO readback fields, `AUXI2C_PAD_ALL_PWR_OK`, DSC double-buffer update pending, DSCC underflow/overflow status, DSC error counters, rate-buffer fullness, perfmon active/state/status bits, and counter values.
- Several fields are control/status sensitive by naming convention. `*_INT_EN`, `*_STATUS`, `*_ACK`, `*_UPDATE_PENDING`, `*_DONE`, `*_PWR_STATE`, and `*_PWR_FORCE` fields should be treated according to their hardware semantics; this header only exposes bit layout, not legal values or side effects.

## Dependencies

- Direct DCN 3.5.1 include sites visible in this tree:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`
- Register addresses come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`.
- `dcn351_resource.c` includes this header and defines the local `SR`, `SRI`, `SRII`, and related macros that combine offset/header symbols into register tables.
- DDC/GPIO consumers depend on `DC_GPIO_AUX_CTRL_5__DDC_PAD<n>_I2CMODE` through `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/ddc_regs.h`.
- DSC consumers depend on the `DSC_TOP`, `DSCC`, and `DSCCIF` field names matching the `DSC_REG_LIST_DCN20` and `DSC_REG_LIST_SH_MASK_DCN20` conventions in `sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.h` and later DCN DSC headers.
- Panel/backlight code depends on the PWRSEQ/PWM layout via panel-control register lists and helpers in `dcn301_panel_cntl.*`, `dcn31_panel_cntl.*`, and related resource construction for DCN 3.x parts.
- Some missing or ASIC-specific DSC fields are supplied outside this generated block: `dcn351_resource.c` locally defines `DSCC0_DSCC_CONFIG0__ICH_RESET_AT_END_OF_LINE` shift/mask before including register helper machinery.

## Risks And Invariants

- Generated-map fidelity is the core invariant. A wrong shift or mask can silently write the wrong hardware bits while compiling cleanly.
- Macro spelling is API. Token-pasted users require exact register prefixes, field names, double-underscore separators, and `__SHIFT`/`_MASK` suffixes.
- The chunk starts mid-register. `DC_GPIO_AUX_CTRL_2` masks for `DC_GPIO_HPD12_FALLSLEWSEL`, `HPD34`, `HPD56`, and `*_SPIKERCEN` are visible here, but their shift definitions are just before line 35440.
- The chunk ends mid-perfmon sequence. `DC_PERFMON19_PERFCOUNTER_CNTL` and `CNTL2` are visible, but `DC_PERFMON19_PERFCOUNTER_STATE`, `PERFMON_CNTL`, counter value, and readback fields continue after line 37660.
- PWRSEQ0 and PWRSEQ1 fields are nearly identical. Copying a field from one instance to the other or using the wrong instance prefix would compile in many token-pasting contexts but drive the wrong panel/backlight sequencer.
- DSCC0, DSCC1, and DSCC2 are highly repetitive. Instance skew in PPS config, interrupt bits, memory power, or error counters would affect only one DSC engine and may show up as mode-specific compression failures.
- DSC PPS fields are tightly packed and include multi-field registers such as range QP/BPG entries. Off-by-one range fields or incorrect signedness interpretation for BPG offsets are not detectable from this header alone.
- `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` fields are full-register masks named reserved. They should not be treated as documented public controls without hardware guidance.
- Perfmon fields pack multiple state lanes and interrupt status/ack bits into the same registers. Incorrect use of ACK masks can clear latched state, and incorrect read-select fields can return the wrong counter half/value.
- Many masks use the `L` suffix. Consumers should keep them in unsigned 32-bit register paths to avoid signed-extension surprises on masks with bit 31 set, such as `0x80000000L` and `0xE0000000L`.

## Unresolved Cross-Chunk References

- The first `DC_GPIO_AUX_CTRL_2` shift definitions are in the previous chunk, immediately before line 35440.
- The rest of the `DC_PERFMON19` block continues in the next chunk after line 37660.
- Absolute register offsets, base-index mappings, and instance address construction are outside this chunk and must be resolved through `dcn_3_5_1_offset.h` plus DCN 3.5.1 resource/register helper code.
- Field reset defaults, legal enumerated values, read/write permissions, and write-one-to-clear behavior are not encoded here; those details must come from hardware documentation or the consuming AMD display code.
- The generated source database for these constants is not present in this repository slice, so this chunk alone cannot prove the masks match the ASIC register specification.
