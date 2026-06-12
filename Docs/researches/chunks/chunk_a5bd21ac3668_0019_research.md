# Chunk Research: chunk_a5bd21ac3668_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 44413-46869

## Scope

This chunk is a generated register shift/mask section for AMD DCN 2.1 Display Stream Compression hardware. It contains preprocessor constants only: `*_SHIFT` values and `*_MASK` bitmasks for fields in DSC top, DSCCIF, DSCC, and DC perfmon register blocks. There are no C functions, structs, declarations with storage, or executable statements in the requested range.

The range starts at `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS`, after the earlier `DSCC0_DSCC_CONFIG0`, `DSCC0_DSCC_CONFIG1`, and `DSCC0_DSCC_STATUS` fields, and ends after only the `SHIFT` define for `DSCC4_DSCC_RATE_CONTROL_BUFFER0_MAX_FULLNESS_LEVEL`. The corresponding mask and later DSCC4 fullness/debug-bus fields are outside this chunk.

## APIs And Register Fields

The API surface is the macro namespace consumed by AMD display register-helper code. Each visible register field has a pair like:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The chunk contains 2,139 `#define` lines. Visible register groups include:

- `DSCC0_*`: tail of the DSC0 DSCC block, from interrupt/status-control fields through PPS config, memory power, error counters, fullness counters, and test debug bus rotate.
- `DC_PERFMON19_*`: DSC0 performance monitor control, counter control, counter state, interrupt/status/ack, low/high counter-value fields, and read-selection fields.
- `DSC_TOP1` through `DSC_TOP4`: top-level DSC clock/debug fields for DSC instances 1-4, including `DSC_CLOCK_EN`, clock-gating disables, `DSC_DBG_EN`, and test clock mux select.
- `DSCCIF1` through `DSCCIF4`: input interface config fields for underflow recovery/status/interrupt enable, input pixel format, bits per component, double-buffer pending status, picture width, and picture height.
- `DSCC1` through most of `DSCC4`: compressor core fields for configuration, status, interrupt enables/status bits, PPS registers 0-22, memory power control, squared-error counters, max absolute error counters, and rate-buffer fullness counters.
- `DC_PERFMON20`, `DC_PERFMON21`, and `DC_PERFMON22`: performance monitor field definitions corresponding to DSC instances 1, 2, and 3.

The DSCC PPS fields map the DRM DSC picture parameter set and rate-control state into hardware registers: DSC version, line buffer depth, bits per component/pixel, RGB/native 4:2:2/native 4:2:0 flags, picture and slice dimensions, chunk size, initial delays, scale intervals, BPG offsets, initial/final offsets, flatness QP bounds, RC model size, RC buffer thresholds 0-13, and RC range parameters 0-14.

## Control Flow

There is no local control flow. Runtime control flow appears in consumers that include this header with the corresponding DCN 2.1 offset header and build register tables.

The relevant DSC flow in the display driver is:

- `dsc2_construct()` stores `dcn20_dsc_registers`, `dcn20_dsc_shift`, and `dcn20_dsc_mask` tables for a DSC instance.
- `dsc2_validate_stream()` and `dsc2_set_config()` call `dsc_prepare_config()` to convert a display DSC config into `struct dsc_reg_values`.
- `dsc_write_to_registers()` uses `REG_SET*` helpers and field names such as `DSCC_PPS_CONFIG1`, `BITS_PER_PIXEL`, and `CHUNK_SIZE`. Those helpers ultimately use the shift/mask values defined here to pack fields into MMIO register writes.
- `dsc2_enable()` and `dsc2_disable()` use `DSC_TOP_CONTROL.DSC_CLOCK_EN`, whose instance-specific definitions are present here for `DSC_TOP1` through `DSC_TOP4` and in adjacent chunks for other instances.
- `dsc2_read_state()` and `dsc2_read_reg_state()` use `REG_GET`/`REG_READ` to unpack PPS and status fields with these masks.

Performance monitor and debug fields in this chunk do not implement control flow themselves; they provide the bit positions for code that programs or reads DC perfmon counters and DSC debug state elsewhere.

## State And Data Effects

This chunk mutates no software state. Its values define how software reads and writes hardware state:

- DSCC interrupt fields track rate-buffer overflow/underflow and rate-control buffer-model overflow events for buffers/models 0-3, plus matching interrupt enable bits.
- DSCCIF fields expose input-interface underflow recovery/status/interrupt enable and input stream format metadata.
- PPS fields program the active compression picture parameter set and rate-control model for each DSCC instance.
- Memory power fields select default low-power state, force/disable memory power behavior, and expose memory power state for DSCC core and native 4:2:2 memory.
- Error and fullness fields expose diagnostic counters: squared error lower/upper words per component, max absolute error per component, rate-buffer max fullness, and rate-control-buffer max fullness.
- Perfmon fields configure event selection, counted-value type, increment/run/stop/start modes, counter state, interrupt status/ack bits, and counter low/high readback.

Correct state interpretation depends on pairing these `*_SHIFT` and `*_MASK` constants with the matching register addresses from `dcn_2_1_0_offset.h`.

## Dependencies

- This header is protected by `_dcn_2_1_0_SH_MASK_HEADER` and is included by DCN 2.1 display code together with `dcn_2_1_0_offset.h`.
- Consumers rely on token-pasting helper macros such as `DSC_SF(reg_name, field_name, post_fix)` in `dcn20_dsc.h`, which resolve names like `DSCC0_DSCC_PPS_CONFIG1__BITS_PER_PIXEL_MASK`.
- Register access helpers from the AMD display stack, including `REG_SET`, `REG_SET_2`, `REG_SET_6`, `REG_GET`, `REG_UPDATE`, and `REG_WAIT`, combine register offsets with these masks/shifts.
- DSC programming depends on structures and helpers outside this chunk: `struct dcn20_dsc`, `struct dsc_reg_values`, `struct drm_dsc_config`, `dsc_prepare_config()`, `calc_rc_params()`, and `dscc_compute_dsc_parameters()`.
- The repeated instance naming scheme depends on matching generated register address names: `DSC_TOPn_*`, `DSCCIFn_*`, `DSCCn_*`, and `DC_PERFMON19..22_*`.

## Risks And Invariants

- The file is generated-style hardware metadata. Manual edits are high risk because a single wrong mask or shift silently corrupts MMIO programming or readback.
- Instance consistency is an invariant. `DSCC1`, `DSCC2`, `DSCC3`, and `DSCC4` mostly repeat the same field layout; divergence must reflect actual hardware, not formatting drift.
- Width constraints are encoded only by masks. For example, `BITS_PER_PIXEL` is 10 bits, picture/slice dimensions are 16 bits, RC range QP fields are 5 bits, BPG offsets are 6 bits, and fullness counters use 18-bit masks. Callers must provide values that fit before packing.
- Some status/ack/control fields share registers. Incorrect write values can clear or enable interrupt conditions unexpectedly, especially in `DSCC*_DSCC_INTERRUPT_CONTROL_STATUS` and `DC_PERFMON*_PERFMON_CVALUE_INT_MISC`.
- This line range is not a syntactically independent semantic unit. It starts after the DSCC0 config/status definitions and ends before the DSCC4 rate-control fullness block is complete.
- `DSCCIF*_CONFIG0__BITS_PER_COMPONENT` has the same field name as `DSCC*_PPS_CONFIG0__BITS_PER_COMPONENT`; consumer code uses special-case token-pasting in some places to avoid duplicate-field-name ambiguity.
- The visible DC perfmon numbering is offset from DSC instance numbering: DSC0 uses `DC_PERFMON19`, DSC1 uses `DC_PERFMON20`, DSC2 uses `DC_PERFMON21`, and DSC3 uses `DC_PERFMON22`; a merged map must preserve that association.

## Unresolved Cross-Chunk References

- The matching `DSCC0_DSCC_CONFIG0`, `DSCC0_DSCC_CONFIG1`, and `DSCC0_DSCC_STATUS` definitions immediately precede this chunk.
- The mask for `DSCC4_DSCC_RATE_CONTROL_BUFFER0_MAX_FULLNESS_LEVEL` and the remaining DSCC4 rate-control fullness/debug-bus definitions immediately follow this chunk.
- DSC0 top-level and DSCCIF0 field definitions are outside this range but are needed for the full DSC0 register table.
- Later DSC instances beyond DSCC4, if present in this file, are outside the range.
- The corresponding register addresses in `dcn_2_1_0_offset.h` are outside this chunk and are required to validate complete MMIO mappings.
- The actual register programming and readback behavior is implemented in display DSC and perfmon code outside this generated mask header.
