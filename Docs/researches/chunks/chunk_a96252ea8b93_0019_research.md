# Chunk Research: chunk_a96252ea8b93_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 44717-47169

## Scope

This chunk is part of a generated AMD DCN 3.1.5 ASIC register shift/mask header. It contains preprocessor constants for register bitfield positions and masks, not executable C logic. The chunk defines 2,143 macros in the requested range: 1,071 `__SHIFT` constants and 1,072 `_MASK` constants. Consumers use these symbols with register access helpers elsewhere in the DRM AMD display driver to encode, decode, and update hardware register fields.

The chunk starts in the middle of the `PWRSEQ1_DC_GPIO_PWRSEQ_EN` register field list and ends in the middle of the `APG0_APG_SPARE` field list.

## APIs And Exposed Constants

The API surface is the macro namespace exposed by the header. Each register field is represented as a pair:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of the field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field in the 32-bit register.

The main register blocks covered are:

- `PWRSEQ1_*`: panel power sequencing, GPIO power sequence control, panel timing delays, backlight PWM control, PWM grouped register lock/update behavior, reference dividers, and spare bits.
- `DSCC0_*`, `DSCC1_*`, `DSCC2_*`: Display Stream Compression controller fields for DSC slice configuration, PPS payload registers, rate-control thresholds, quantization ranges, memory power control, error counters, fullness counters, and debug bus rotation.
- `DSCCIF0_*`, `DSCCIF1_*`, `DSCCIF2_*`: DSC input interface configuration, underflow recovery/status/interrupt fields, pixel format, bits per component, and picture dimensions.
- `DSC_TOP0_*`, `DSC_TOP1_*`, `DSC_TOP2_*`: DSC top-level clock gating and debug mux controls.
- `DC_PERFMON19_*` through `DC_PERFMON22_*`: performance monitor counter control, stop/count-off selection, counter state, monitor state, report count, interrupts, current value, high/low result registers, and read selectors.
- `HPO_TOP_*`: high-performance output top-level clock gating and IO enable control.
- `DP_STREAM_MAPPER_CONTROL0` through `DP_STREAM_MAPPER_CONTROL3`: stream-to-link target selection.
- `AFMT5_*`: HDMI audio formatter packet control, audio infoframes, IEC 60958 channel status, CRC controls/results, ramp generator controls, status, source control, and memory power control.
- `DME5_*`: HDMI DME metadata packet enable/update, generic data/control, and memory control fields.
- `VPG5_*`: video packet generator generic packet access/data, frame update and immediate update controls for generic packets 0-14, status/conflict reporting, memory power, ISRC data access, and MPEG infoframe fields.
- `DP_STREAM_ENC0_*`: DP stream encoder clock control, pixel/audio input muxes, clock-ramp FIFO status/control, and spare bits.
- `APG0_*`: DP audio packet generator reset/enable, debug generator, packet source selection, audio CRC, status, memory power, and the start of the spare register.

## Control Flow

There is no runtime control flow in this chunk. The only structure is declarative grouping:

1. Comment markers identify hardware address blocks, such as `dce_dc_dsc0_dispdec_dscc_dispdec`.
2. Per-register comments introduce a register symbol group, such as `DSCC0_DSCC_PPS_CONFIG10`.
3. `#define` lines enumerate field shifts first and matching masks second.

Runtime behavior is created by external driver code that includes this header and passes these constants to register read-modify-write helpers. This chunk itself performs no branching, no function calls, and no state mutation.

## State Model

The represented state is hardware register state. Important state categories visible in the chunk include:

- Panel and backlight sequencing: `PWRSEQ1_PANEL_PWRSEQ_*`, `PWRSEQ1_BL_PWM_*`, and GPIO power sequencing fields describe enable bits, override bits, polarity bits, timing delays, divider values, PWM period/duty behavior, and update locks.
- DSC compressor configuration: `DSCC[0-2]_DSCC_CONFIG*` and `DSCC[0-2]_DSCC_PPS_CONFIG*` encode DSC PPS fields including DSC version, bits per component, bits per pixel, chunk size, picture/slice geometry, initial delays, scale intervals, BPG offsets, rate-control model size, buffer thresholds, and QP range tables.
- DSC status and diagnostics: `DSCC[0-2]_DSCC_STATUS`, interrupt status/enables, squared-error accumulators, max absolute error, buffer fullness, and debug bus rotation expose hardware state and test/debug data.
- Clock and power state: DSC top clock controls, HPO clock gates, AFMT/DME/VPG/APG memory power controls, and APG/DP stream encoder clock controls expose low-power and clock-gating state.
- Performance monitoring: `DC_PERFMON19` through `DC_PERFMON22` define counter selection, run conditions, interrupt state/acknowledge fields, current counter values, and read selection.
- Audio/video packet state: `AFMT5`, `VPG5`, and `APG0` fields encode packet scheduling, immediate/frame-synchronous update pending bits, audio channel metadata, CRC state, infoframe contents, and stream IDs.

## Dependencies

This chunk depends on the broader generated register header contract:

- Register address macros are expected elsewhere, likely in the matching `dcn_3_1_5_offset.h` or adjacent generated headers. This file only provides field shifts and masks.
- Driver helper macros/functions elsewhere must know the naming convention and use these constants for bitfield packing/unpacking.
- The duplicated DSC and PERFMON patterns depend on consistent instance numbering: `DSCC0`/`PERFMON19`, `DSCC1`/`PERFMON20`, `DSCC2`/`PERFMON21`, and HPO `PERFMON22`.
- Hardware documentation or generator input is the source of truth for field widths and bit positions; this chunk does not validate semantic ranges beyond the masks.

No local C types, functions, structs, enums, or include dependencies are introduced in this range.

## Risks

- Because this is generated hardware interface data, a single incorrect mask or shift can silently corrupt register programming. The risk is highest for fields that control clocks, power, resets, interrupt acknowledgements, or hardware update timing.
- The repeated DSC instance blocks are mostly parallel but not perfectly identical. For example, `DSCC0_DSCC_CONFIG0` includes `ICH_RESET_AT_END_OF_LINE`, while the visible `DSCC1` and `DSCC2` config blocks in this chunk do not. Consumers must not assume every instance has the same fields.
- Several fields are status/acknowledge style bits, such as performance monitor interrupt acknowledge, VPG conflict clear, APG CRC done clear, and FIFO/reset status fields. Incorrect write semantics in consumers could clear or miss hardware events.
- Grouped update controls in `PWRSEQ1_BL_PWM_GRP1_REG_LOCK`, `VPG5_VPG_GSP_FRAME_UPDATE_CTRL`, and `VPG5_VPG_GSP_IMMEDIATE_UPDATE_CTRL` imply synchronization requirements. Consumers need to respect pending/update bits rather than writing data and control registers in arbitrary order.
- Full-width masks such as `0xFFFFFFFFL` appear for spare or data registers. These are expected for raw 32-bit data fields but can hide accidental writes if used without field-specific validation.

## Unresolved Cross-Chunk References

- The range begins after the start of `PWRSEQ1_DC_GPIO_PWRSEQ_EN`. The visible lines include `PWRSEQ1_DC_GPIO_PWRSEQ_EN__DC_GPIO_BLON_EN__SHIFT` and masks for `DC_GPIO_VARY_BL_EN`, `DC_GPIO_DIGON_EN`, and `DC_GPIO_BLON_EN`, but earlier shift definitions for the first two fields are outside this chunk.
- The range ends at `APG0_APG_SPARE__APG_SPARE__SHIFT`. The matching `APG0_APG_SPARE__APG_SPARE_MASK` is not visible in this chunk and is expected to be in the following chunk if the generated pair pattern continues.
- Register address definitions, inclusion sites, and the actual read/write helpers are outside this chunk. This report can identify field groups and likely hardware semantics, but not every consumer path.
