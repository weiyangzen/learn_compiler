# Chunk Research: chunk_833a7d06c019_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 17319-19837

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header slice. It contains only C preprocessor constants for hardware register fields: `*_SHIFT` bit positions and `*_MASK` bit masks. There are no functions, structs, enums, storage declarations, or executable statements.

The line range begins inside the `DSCL1_LB_V_COUNTER` field list and ends after `CM2_CM_GAMCOR_RAMA_REGION_0_1`. Within the range there are 2113 `#define` entries: 1056 shift definitions and 1057 mask definitions. The one-count skew is caused by the chunk starting after `DSCL1_LB_V_COUNTER__V_COUNTER__SHIFT`, while still including that field's mask.

## APIs And Data Defined

The visible API is the macro namespace consumed by AMD display register-table code. The naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT` for a field lsb.
- `<REGISTER>__<FIELD>_MASK` for the 32-bit field mask.

The chunk covers these register families:

- Tail of `DSCL1`: `LB_V_COUNTER` chroma counter fields, DSCL LUT/LB memory power control and status, output-buffer control, and OBUF memory power control.
- Complete visible `CM1` DPP color-management block under `dce_dc_dpp1_dispdec_cm_dispdec`: control, post-CSC, gamut remap, bias, gamcor LUT and RAM A/B piecewise-linear regions, blend-gamma LUT and RAM A/B regions, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT/RAM A/B regions, 3D LUT, and CM test/debug registers.
- `DC_PERFMON13` under `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: perf-counter control, secondary counter control, state, perfmon control, counter value, high/low readout, and interrupt/misc fields.
- `DPP_TOP2` top-level DPP block: DPP clock enable/gating controls, soft reset, DPP CRC values and control, and host-read control.
- `CNVC_CFG2` converter/config block: surface pixel format, format expansion/conversion/crossbar/clamping, FP scale/bias, color keyer, alpha two-bit LUT, pre-dealpha/pre-realpha, pre-CSC matrices, coefficient format, and pre-degamma mode.
- `CNVC_CUR2` cursor block: cursor mode/enable/expansion and cursor colors plus floating-point cursor scale/bias.
- `DSCL2` scaler block: coefficient RAM selection/data, scaler mode/taps/control, two-tap controls, manual replicate, horizontal/vertical scale ratios and init values for luma/chroma, black color, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer format/memory/counter, DSCL memory power, and OBUF controls.
- Beginning of `CM2`: control, post-CSC, gamut remap, bias, gamcor control/LUT/RAM A setup, and `CM2_CM_GAMCOR_RAMA_REGION_0_1`.

The macros are chip-specific compile-time constants, not a callable C API. They are paired with register offsets from `dcn_3_0_0_offset.h` and expanded by display-core helper macros into register-address, shift, and mask tables.

## Control Flow

There is no runtime control flow in this header chunk. Runtime behavior is created by consumers that include `dcn_3_0_0_sh_mask.h` and use the constants with register-helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and generated `*_REG_LIST` / `*_MASK_SH_LIST` tables.

The primary flow implied by this chunk is DPP setup:

- `dcn30_resource.c` includes this header, builds `dpp_regs[]`, `tf_shift`, and `tf_mask` via `DPP_REG_LIST_DCN30` and `DPP_REG_LIST_SH_MASK_DCN30`, then hands those tables to DPP construction.
- `dcn30_dpp.h` maps instance-0 field names such as `DSCL0_*`, `CNVC_CFG0_*`, and `CM0_*` into generic DPP shift/mask structures; the same table shape is reused for DPP instances including the `1` and `2` macros visible here.
- DPP implementation code then programs scaler, cursor, converter, color matrix, gamma, blend-gamma, shaper, memory-power, and CRC fields through the generic register helper layer.
- `DC_PERFMON13` constants are available for DC performance-monitor register programming and counter reads, although this chunk itself only defines field positions.

Thus this range is data for later hardware access paths. It does not choose branches, loop, poll, or call into other code by itself.

## State And Data Effects

The macros do not allocate or mutate software state directly. Their effects are indirect and hardware-facing:

- `DSCL1` / `DSCL2` fields control scaler coefficient RAM addressing and tap data, scaler mode, tap counts, 2-tap behavior, scale ratios, filter init fractions/integers, recout and MPC geometry, line-buffer format and partitioning, blanking, overscan, update/autocal state, and scaler/OBUF memory power.
- `CNVC_CFG2` and `CNVC_CUR2` fields affect pixel format conversion, alpha handling, color keying thresholds, pre-dealpha/pre-realpha, pre-CSC matrices, pre-degamma selection, cursor enable/mode/color, and cursor FP scale/bias.
- `CM1` and `CM2` fields affect DPP color management: bypass/update-pending bits, post-CSC matrices, gamut remap matrices, color bias, gamma-correction LUT access, RAM A/B PWL region programming, blend-gamma RAM programming, shaper programming, 3D LUT data/control, dealpha, HDR multiplier, and CM memory power.
- `DPP_TOP2` fields affect DPP clock enable, clock-gating disables, soft reset, host-read control, and CRC capture/control.
- `DC_PERFMON13` fields affect performance counter event selection, run/active state, counted-value controls, stop controls, interrupt bits, and counter value reads.

Correct behavior depends on exact shift/mask pairings. A wrong constant can compile cleanly while changing unrelated hardware bits during read-modify-write operations.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h` supplies the register offsets and base-index macros paired with these field definitions.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.c` includes this header and constructs DCN30 resource tables, including DPP register, shift, and mask tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h` defines `DPP_REG_LIST_DCN30`, `DPP_REG_LIST_SH_MASK_DCN30_COMMON`, and `DPP_REG_LIST_SH_MASK_DCN30_UPDATED`, which consume many of the `CM*`, `CNVC*`, `DSCL*`, and `DPP_TOP*` fields in this chunk through macro expansion.
- DPP implementation files under `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/` provide the runtime programming logic for scaler, converter, cursor, color-management, and transfer-function operations using those tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn30/`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn30/`, and DMUB DCN30 sources also include this same generated header, though not every include path uses fields from this specific range.
- `reg_helper.h` and the display block headers provide the token-pasting layer that turns symbolic register/field names into these `__SHIFT` and `_MASK` constants.

## Risks And Invariants

- This is generated hardware-definition data. Manual edits are high risk because single-bit drift in either a shift or mask can silently program the wrong register field.
- The chunk boundaries are not semantic boundaries. The first visible line is not the first field of `DSCL1_LB_V_COUNTER`, and the final line is followed by more `CM2_CM_GAMCOR_RAMA_REGION_*` definitions.
- Every field must keep its `_SHIFT` and `_MASK` definitions consistent. For example, `CM*_..._C11_C12` and similar packed matrix registers rely on paired 16-bit low/high masks matching shifts `0x0` and `0x10`.
- Multi-instance blocks must stay instance-aligned. `DSCL1`/`CM1` and `DSCL2`/`CM2` represent replicated DPP hardware instances; consumers often use generic instance-0 field lists and expect same-layout definitions across instances.
- RAM A/RAM B transfer-function register groups use repeated field names and repeated region-pair layouts. Copy or generator mistakes can compile while corrupting LUT region boundaries, slopes, bases, or offsets.
- Several fields represent status/current/pending bits, such as `*_MODE_CURRENT`, `*_UPDATE_PENDING`, memory power state, perf-counter active/state, CRC status, and coefficient RAM select current. Consumers must treat these as status/readback fields where appropriate, not ordinary writable configuration.
- Numeric constants use a trailing `L`. Regeneration or formatting should preserve the integer form expected by Linux display register helpers.

## Unresolved Cross-Chunk References

- `DSCL1_LB_V_COUNTER__V_COUNTER__SHIFT` and the `DSCL1_LB_MEMORY_CTRL` context immediately precede this range, so the complete `DSCL1_LB_V_COUNTER` group requires the previous chunk.
- `CM2_CM_GAMCOR_RAMA_REGION_2_3` and the rest of CM2 gamcor RAM A/B, blend-gamma, shaper, 3D LUT, and later CM2 fields continue after line 19837.
- The full include guard, file provenance, earlier DPP0/DPP1 definitions, and later DPP/CM blocks are outside this slice.
- Register offsets and base indices are not in this header chunk; they must be resolved from `dcn_3_0_0_offset.h`.
- The actual semantics for each numeric enum value, such as scaler modes, pixel formats, gamma modes, gamut modes, perf-counter events, and memory-power states, are not encoded here and must be inferred from hardware documentation or consumer code.
- The generator/source database that produced this header is not visible in the chunk, so correctness can only be cross-checked against sibling ASIC headers and runtime consumers.
