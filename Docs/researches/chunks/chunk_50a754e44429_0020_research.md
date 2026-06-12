# Chunk Research: chunk_50a754e44429_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 46963-49539

## Scope

This chunk is a generated-style AMD DCN 3.1.6 register shift/mask header segment. It contains only C preprocessor constants and address-block comments; there are no functions, structs, variables, executable statements, loops, branches, or preprocessor conditionals in the requested range.

The range starts in the tail of `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*`, covers complete reserved macro-control banks for `DCIO_UNIPHY2` through `DCIO_UNIPHY6`, covers two panel power sequencing instances (`PWRSEQ0` and `PWRSEQ1`), covers DSC compressor instance 0 and instance 1 including their DSCC, DSCCIF, DSC_TOP, and DC_PERFMON blocks, and then starts DSC compressor instance 2. The chunk ends inside `DSCC2_DSCC_PPS_CONFIG20`: the visible range includes its shift macros but not its corresponding masks.

Within the requested range there are 2,056 `#define` lines: 1,030 `__SHIFT` macros and 1,026 `_MASK` macros. The four-macro imbalance is from the chunk ending before the masks for `DSCC2_DSCC_PPS_CONFIG20`.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible address blocks are:

- `dce_dc_dcio_dcio_uniphy2_dispdec` through `dce_dc_dcio_dcio_uniphy6_dispdec`
- `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`
- `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`
- `dce_dc_dsc0_dispdec_dscc_dispdec`
- `dce_dc_dsc0_dispdec_dsccif_dispdec`
- `dce_dc_dsc0_dispdec_dsc_top_dispdec`
- `dce_dc_dsc0_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`
- The equivalent DSC1 blocks, with `DC_PERFMON20`
- The start of `dce_dc_dsc2_dispdec_dscc_dispdec`

The `DCIO_UNIPHY*` portion exports one full-width `UNIPHY_MACRO_CNTL_RESERVED` field for each reserved register. For `UNIPHY2` through `UNIPHY6`, reserved entries 0-57 are complete in this chunk. For `UNIPHY1`, only reserved entries 46-57 are visible because the chunk starts after the beginning of that block.

The `PWRSEQ0` and `PWRSEQ1` blocks expose identical field layouts for panel GPIO and backlight sequencing. Visible registers include GPIO enable/control/mask/readback fields for `VARY_BL`, `DIGON`, and `BLON`; panel power-sequence control and state fields; power-up/power-down delay fields; reference divider fields; backlight PWM count, enable, fractional, period, update, and lock fields; and a full-width spare register.

The `DSCC0`, `DSCC1`, and partial `DSCC2` blocks expose Display Stream Compression compressor fields. Complete instances 0 and 1 include DSCC configuration/status, interrupt status/enables for rate-buffer overflow/underflow and rate-control-model overflow, PPS programming registers 0-22, memory power control, error accumulation counters, max absolute error counters, max fullness-level counters, and debug-bus rotation fields. Instance 2 is visible from `DSCC2_DSCC_CONFIG0` through the shift side of `DSCC2_DSCC_PPS_CONFIG20`.

The `DSCCIF0` and `DSCCIF1` blocks expose input-interface recovery, underflow interrupt/status, input pixel format, bits-per-component, double-buffer pending, picture width, and picture height fields. `DSC_TOP0` and `DSC_TOP1` expose DSC clock-enable, clock-gate-disable, debug-enable, and test-clock mux fields. `DC_PERFMON19` and `DC_PERFMON20` expose performance counter event selection, run/interrupt/restart controls, state selection for counters 0-7, perfmon report/run controls, interrupt status/ack fields, and low/high counter value fields.

## Control Flow

There is no software control flow in this chunk. The ordering is generated register-map order:

1. Finish the visible tail of `DCIO_UNIPHY1` reserved macros.
2. Emit complete `DCIO_UNIPHY2` through `DCIO_UNIPHY6` reserved macro-control banks.
3. Emit complete `PWRSEQ0` then `PWRSEQ1` panel/backlight sequencing field layouts.
4. Emit complete DSC0 compressor, input-interface, top-control, and perfmon fields.
5. Emit complete DSC1 compressor, input-interface, top-control, and perfmon fields.
6. Start DSC2 compressor fields and stop mid-`DSCC2_DSCC_PPS_CONFIG20`.

Runtime control flow is in code that includes this header. The implied consumer flow is to select a register offset from the matching DCN 3.1.6 offset header, use the field's `__SHIFT` and `_MASK` constants to pack or extract a value, and perform the actual MMIO read/write through AMD display register helpers.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They only add constants to the C preprocessor namespace.

When consumed by driver code, the fields represent hardware state in several domains:

- UNIPHY reserved macro-control registers: opaque full-width state associated with display PHY instances.
- PWRSEQ panel sequencing: GPIO output enables, pull-up/down and receiver state, panel target state, DIGON/SYNCEN/BLON override and polarity, sequencing done/state readback, power-up/power-down delays, PWM duty/period/fractional enable, frame-synchronized update state, and register-lock/update-pending state.
- DSC compressor programming: slice counts, DSC PPS fields, picture and slice dimensions, delay and scale parameters, BPG offsets, initial/final offsets, RC model size, flatness QP, RC edge and quant limits, buffer thresholds, and per-range min/max QP plus BPG offsets.
- DSC error/diagnostic state: squared-error counters, max absolute error counters, rate-buffer fullness counters, rate-control-buffer fullness counters, debug-bus rotate controls, and rate-buffer interrupt status/enables.
- DSC interface/top state: underflow recovery/status/interrupt, input pixel format, bits per component, double-buffer pending, clock enables, clock-gating controls, and debug clock muxing.
- Perfmon state: selected events, counter value selection, increment/run modes, hardware start/stop gating, interrupt status/ack bits, active/restart state, report count, and 32-bit/extended counter values.

Many registers are packed 32-bit words. Consumers must preserve unrelated fields when performing read-modify-write operations unless the hardware programming sequence explicitly allows full-register writes. Full-width masks such as `0xFFFFFFFFL` indicate a macro exposes the entire register payload; they do not by themselves define safe write semantics.

## Dependencies

This header depends on the matching DCN 3.1.6 offset/address header for actual MMIO offsets and base indices. The shift/mask macros here do not encode register addresses, reset values, access permissions, read-only/write-only behavior, write-one-to-clear rules, required delays, or polling requirements.

Runtime consumers are AMDGPU display code and generated/register-helper macros that combine offsets with these masks and shifts, usually through `REG_SET_FIELD`-style helpers. The meaningful consumers for this chunk are panel power sequencing, backlight PWM control, DSC setup, DSC input-interface configuration, DSC clock/debug control, DSC diagnostics, perfmon setup/readback, and possibly low-level DCIO/PHY code that preserves reserved UNIPHY state.

The repeated instance patterns are dependencies in practice. `PWRSEQ0` and `PWRSEQ1` share a layout but map to different hardware instances. `DSCC0`, `DSCC1`, and `DSCC2` share the DSCC register schema, while only the complete schemas for instances 0 and 1 are visible in this chunk. `DC_PERFMON19` is tied to the DSC0 perfmon block and `DC_PERFMON20` to the DSC1 perfmon block by address-block placement.

## Risks And Invariants

- Boundary incompleteness: line 46963 starts after the beginning of `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*`, so this chunk does not show entries 0-45 for that instance.
- Boundary incompleteness: line 49539 stops inside `DSCC2_DSCC_PPS_CONFIG20`, after `RANGE_MAX_QP10__SHIFT`; the `RANGE_BPG_OFFSET10__SHIFT` and all masks for that register are in the next chunk.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must be taken from the same register instance; confusing `PWRSEQ0` with `PWRSEQ1`, `DSCC0` with `DSCC1`/`DSCC2`, or `DC_PERFMON19` with `DC_PERFMON20` would compile but target the wrong hardware field.
- Repetition is intentional. The PWRSEQ and DSCC/DSCCIF/DSC_TOP/PERFMON layouts mirror across instances, so mechanical changes should preserve instance-specific prefixes and field ordering unless checked against the register database.
- Generated-header errors compile cleanly. A wrong bit position or mask would silently corrupt panel sequencing, backlight PWM behavior, DSC PPS programming, interrupt handling, or diagnostics at runtime.
- Reserved UNIPHY macros expose full-width masks. Their presence does not imply callers may freely write arbitrary values; reserved-bit handling is outside this header.
- Several fields are status, interrupt, ack, lock, or update-pending bits by name. This header does not state whether they are read-only, write-one-to-clear, self-clearing, or require polling.
- High-bit masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`. Consumers should keep 32-bit register semantics in mind and avoid signedness or widening mistakes when composing field values.
- DSC PPS fields represent packed protocol parameters. Values must be validated by higher-level DSC logic; this header only provides the bit layout.

## Unresolved Cross-Chunk References

- Previous chunk is needed for `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED45` and for any address-block context immediately before line 46963.
- Next chunk is needed for the rest of `DSCC2_DSCC_PPS_CONFIG20`, the remaining `DSCC2` PPS/configuration registers, and any following `DSCCIF2`, `DSC_TOP2`, or DSC2 perfmon blocks.
- Earlier and later chunks are needed for file-level include guards, license/header context, complete generated ordering, and any aliases outside this line window.
- The companion DCN 3.1.6 offset header is required to map these field definitions to actual register offsets.
- Driver call sites outside this header are required to determine legal field values, sequencing, interrupt clear behavior, polling rules, clock/power dependencies, and whether reserved fields are preserved or written.
