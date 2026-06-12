# Chunk Research: chunk_9dece9f82e2e_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 27476-30074

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 register shift/mask header. It contains C preprocessor constants only: every visible API item is a `#define` for a hardware register field's bit shift or bit mask. There are no functions, structs, enums, inline helpers, includes, or executable statements in the requested range.

The range starts inside the `ABM0_BL1_PWM_GRP2_REG_LOCK` register field list, after its comment and first `BL1_PWM_GRP2_REG_LOCK__SHIFT` macro. It then covers the rest of the ABM0 backlight/adaptive-backlight field definitions visible in this file slice, complete ABM1, ABM2, and ABM3 address blocks, four OPP output-pipe instance families, DSC remap controls, OPP top/perfmon fields, and ODM0-ODM2 plus the beginning of ODM3. The requested line range ends cleanly after `ODM3_OPTC_WIDTH_CONTROL`; the next `ODM3_OPTC_INPUT_CLOCK_CONTROL` register block is outside this chunk.

## APIs And Data Defined

- The public surface is 2,105 `#define` directives: 1,052 `__SHIFT` constants and 1,053 `_MASK` constants. The one extra mask is caused by the chunk starting after one shift macro from `ABM0_BL1_PWM_GRP2_REG_LOCK`.
- Macro names follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values define the bit position of a field within a 32-bit hardware register. `_MASK` values define the field's 32-bit bitmask, generally with an `L` suffix.
- Register comments and `// addressBlock:` markers group the macros by generated IP/address block. The visible address blocks start at `dce_dc_opp_abm1_dispdec` on line 27748 because this chunk begins in the previous ABM0 block.

Major visible register families include:

- ABM/backlight and adaptive backlight: `ABM0` tail fields and complete `ABM1`, `ABM2`, and `ABM3` blocks. These define PWM ambient/user/target/current/final/minimum duty-cycle fields, ABM enable and automatic update controls, BL update sample rates, double-buffer/lock fields, IPS color-space coefficient selection, ACE slopes/offsets/thresholds, luma statistics, histogram controls, sample-rate controls, histogram bin shift indexes, 24 histogram result registers, and BL master locks.
- DPG test pattern generation for instances 0-3: enable/mode/dynamic-range/bit-depth/resolution controls, ramp offsets and increments, active dimensions, two-color component values, segment offsets, and double-buffer pending status.
- FMT output formatter instances 0-3: clamp lower/upper values for RGB components, dynamic expansion, pixel encoding/subsampling, bit-depth truncation, spatial and temporal dithering, random seeds, clamp color format, side-by-side stereo active width, 4:2:0 memory power controls, and 4:2:2 extra-pixel controls.
- OPP buffer and pipe instances 0-3: active width, display segmentation, overlap, pixel repetition, double-buffer pending status, 3D dummy/spacing parameters, padded pixels, pipe clock enable/status, and digital bypass.
- OPP pipe CRC instances 0-3: CRC enable/continuous/stereo/interlace/pixel/source/one-shot control fields, CRC mask, and A/R/G/B/C result fields.
- DSCRM instances 0-2: DSC forward enable, DSC OPP pipe source, and forward-enable status fields.
- OPP top and performance monitor: OPP clock gating/status, OPP ABM clock enable, and `DC_PERFMON16` counter/perfmon selection, state, mode, event-select, window, accumulator/current-value, and high/low result fields.
- ODM input instances 0-3: soft reset, underflow interrupt/status/clear/current fields, double-buffer pending, input/output segment counts, per-segment source selection, data format/DSC mode, DSC bytes per pixel, and segment/slice width. ODM3 continues beyond the chunk.

## Control Flow

There is no runtime control flow in this chunk. Control flow enters these constants only through macro expansion in DCN display code:

1. A DCN 3.1.6 consumer includes `dcn_3_1_6_offset.h` and this matching `dcn_3_1_6_sh_mask.h`.
2. Register-list macros paste register and field tokens into generated names such as `REG__FIELD_MASK` and `REG__FIELD__SHIFT`.
3. Helper macros such as `FD_MASK`, `FD_SHIFT`, `FD`, `REG_SET`, and `REG_UPDATE` use the constants to pack, update, or extract fields in MMIO register values.
4. Runtime display code then writes or reads hardware registers using addresses from the offset header and field layouts from this mask header.

Bad values in this chunk therefore change runtime behavior indirectly. A wrong shift or mask can make later code set the wrong bitfield while still compiling cleanly.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants describe hardware state layout for adaptive backlight/PWM, histogram and luma statistics, output formatting, dithering, pipe buffers, pipe CRC, DSC forwarding, OPP clocks, performance counters, and ODM input routing.
- Many fields represent hardware synchronization or status state, including `*_REG_LOCK`, `*_REG_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, `*_READBACK_DB_REG_VALUE_EN`, `*_DOUBLE_BUFFER_PENDING`, missed-frame status/clear bits, underflow status/clear/current bits, and clock-on status bits.
- Some fields are writable controls, some are readback/status fields, and some are write-one-to-clear style status clears. The header does not encode access direction; consumers must know the register semantics.
- Instance prefixes are part of the state contract. The same field name under `FMT0` versus `FMT3`, `OPP_PIPE_CRC0` versus `OPP_PIPE_CRC3`, or `ODM0` versus `ODM3` targets a different hardware instance.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` includes this header and builds DMUB register tables. It uses `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` through `DMUB_SF` to initialize per-field mask and shift arrays.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header with `dcn_3_1_6_offset.h`, `reg_helper.h`, and many DC block headers for DCN 3.1.6 resource setup.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; this chunk supplies bitfield layouts, not register addresses.
- Token-pasting helpers in the AMD display stack depend on exact macro spelling. Examples visible in consumers include `REG_OFFSET_EXP(reg_name)`, `FD_MASK`, `FD_SHIFT`, and field-token based `FD(reg__field)` usage.
- Shared DC block code for ABM, formatter, OPP, DSC, CRC, perfmon, and ODM uses similarly named register/field lists across ASIC generations; this file is the DCN 3.1.6-specific field-layout contract.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can redirect writes to adjacent control/status fields and cause display corruption, backlight errors, missed updates, incorrect CRCs, underflow reporting problems, or invalid ODM routing.
- Each field normally needs both a `__SHIFT` and `_MASK` macro. This chunk intentionally appears unbalanced because it starts at line 27476 after `ABM0_BL1_PWM_GRP2_REG_LOCK__BL1_PWM_GRP2_REG_LOCK__SHIFT` on line 27475.
- Repeated instance blocks must remain structurally aligned. ABM1-3, FMT0-3, OPPBUF0-3, OPP_PIPE0-3, OPP_PIPE_CRC0-3, and ODM0-3 expose repeated layouts where a copied field under the wrong instance prefix can compile but program the wrong hardware unit.
- Lock, pending, readback, and update-at-frame-start fields are especially sensitive because they coordinate double-buffered register updates. Incorrect masks can leave updates pending, force immediate updates, or read stale shadow state.
- Status clear fields such as missed-frame clears, underflow clears, and perfmon resets should not be treated like ordinary persistent configuration bits by consumers.
- This is a generated header. Manual edits are high risk unless they are backed by the ASIC register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- The preceding chunk contains the `ABM0_BL1_PWM_GRP2_REG_LOCK` comment and first shift macro, plus the beginning of the ABM0 address block.
- The following chunk contains the remainder of `dce_dc_optc_odm3_dispdec`, starting with `ODM3_OPTC_INPUT_CLOCK_CONTROL`, then later register blocks and the file's eventual closing guard.
- Field access direction, reset values, and side effects are not represented in this header and require hardware documentation or consuming driver code.
- Absolute register addresses require `dcn_3_1_6_offset.h` and the DCN base segment macros used by each consumer.
- The generator or source register database for DCN 3.1.6 is outside this chunk, so generated ordering, omissions, aliases, and naming exceptions cannot be independently justified here.
