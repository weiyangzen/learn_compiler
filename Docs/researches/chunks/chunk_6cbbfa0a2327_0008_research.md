# Chunk Research: chunk_6cbbfa0a2327_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 17523-20055

## Scope

This chunk is a generated-style AMD DCN 1.0 register field header segment. It contains C preprocessor constants for register bit-field shifts and masks only; there are no functions, structs, enums, executable statements, or direct includes in this line range.

The line range starts in the middle of the `DSCL3_SCL_BLACK_OFFSET` register definition, continues through multiple display-controller register blocks, and ends at the `//ABM1_DC_ABM1_HG_RESULT_1` marker before that register's field macros are defined.

## APIs and Defined Surface

The exported surface is the set of `#define` symbols following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended for low-level register access helpers that compose, write, read, or decode memory-mapped display hardware registers. This chunk provides field metadata, not register addresses. The corresponding register-address macros must be resolved from adjacent DCN 1.0 address headers or other chunks of this same oversized header family.

Major macro groups in this chunk:

- `DSCL3_*`: tail of display scaler instance 3 masks for update/autocal, external overscan, OTG blanking, recout/MPC sizes, line-buffer format and memory control/status, DSCL memory power, and output-buffer control/power.
- `CM3_*`: color management block for DPP3, including color matrices, input/output color-space conversion, gamut remap, input/degamma/regamma LUT programming, piecewise-linear RAM A/B region controls, range clamp, denorm, CM output controls, random seeds, and CM memory power state.
- `DC_PERFMON15_*`: DPP3 display-decoder performance monitor field masks.
- `MPCC0_*` through `MPCC3_*`: MPC MPCC instance masks for top/bottom selections, OPP id, alpha/blending control, state-machine control, update locks, offsets, background color, stall status, and status readback.
- `MPC_*`, `ADR_*`, and `CUR*_*`: MPC global configuration, clock/reset, CRC, performance event routing, output muxing, stall window, and vertical-update lock set masks for address and cursor update paths.
- `DC_PERFMON16_*`: MPC performance monitor field masks.
- `ABM0_*`: complete visible ABM0 backlight/ambient-light/adaptive-contrast/histogram/luma-statistics field masks through `ABM0_DC_ABM1_BL_MASTER_LOCK`.
- `ABM1_*`: beginning of ABM1 backlight and ABM control masks through the histogram shift-index registers; the chunk stops just before the `ABM1_DC_ABM1_HG_RESULT_1` fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration ordering:

- Register comments precede the macros for that register.
- Most registers define all `__SHIFT` macros first and then all corresponding `_MASK` macros.
- Repeated hardware instances use the same field layout with different prefixes, such as `MPCC0`-`MPCC3`, `ABM0`/`ABM1`, and `DC_PERFMON15`/`DC_PERFMON16`.

Any operational sequencing is implied by register semantics rather than implemented here. Examples visible in field names include update-pending bits, lock bits, frame-start update selection, missed-frame clear bits, memory-power force/status fields, and LUT read/write controls.

## State and Data Model

The represented state is hardware register state encoded into 32-bit bitfields. Common state categories include:

- Geometry and timing: DSCL overscan, OTG blanking, recout start/size, MPC size, MPCC offsets, and MPC mux/output controls.
- Pixel format and buffering: DSCL line-buffer data format, memory partition settings, OBUF behavior, scaler memory power states.
- Color pipeline configuration: CM3 matrix coefficients, LUT indices/data, degamma/regamma RAM regions, gamut remap, range clamp, denorm, and output conversion controls.
- Synchronization and double-buffering: update-pending, update-at-frame-start, register-lock, readback double-buffer value enable, ignore-master-lock, and update-lock selection fields.
- Performance counters: perfmon counter control, state, interrupt/misc control, high/low value readbacks for DC perfmon instances 15 and 16.
- MPC composition state: MPCC blend mode/alpha/multiplied-alpha flags, state-machine controls, stall status, idle/busy status, muxing, CRC source/control, and global soft reset controls.
- ABM/backlight and statistics state: PWM levels, ABM enable/source, ambient/user/current/final/minimum duty-cycle fields, ACE slope/offset thresholds, histogram/luma summary and min/max counters, sampling rate, bin shift flags/indexes, and lock/read-progress bits.

The masks use `L`-suffixed integer constants, frequently covering full 32-bit fields (`0xFFFFFFFFL`) or upper bits such as `0x80000000L`. Consumers should treat these as unsigned register values even though the suffix is signed-long in C syntax on some platforms.

## Dependencies

Visible dependencies are naming and layout contracts rather than C symbol dependencies:

- These macros depend on the corresponding register names existing in address headers, normally with the same register prefix but without field suffixes.
- Register access code elsewhere must pair each `*_MASK` with its matching `*__SHIFT` to extract or encode field values.
- The chunk is part of a larger generated header. Adjacent chunks define incomplete register groups that begin or end inside this line range.
- Hardware-instance naming must match the rest of the DCN 1.0 register map: `DSCL3`, `CM3`, `DC_PERFMON15`, `MPCC0`-`MPCC3`, `MPC`, `DC_PERFMON16`, `ABM0`, and `ABM1`.

Likely consumers include AMDGPU DC register helper macros and per-block resource code that use generated shift/mask headers to program display scaler, color management, MPC, perfmon, and ABM hardware registers.

## Risks and Edge Cases

- Boundary truncation: line 17523 starts after the `DSCL3_SCL_BLACK_OFFSET` comment and likely after its `__SHIFT` definitions. A per-file report must merge this with the previous chunk to avoid treating the register as mask-only.
- Boundary truncation: line 20055 is only the `//ABM1_DC_ABM1_HG_RESULT_1` marker. Its actual field macros are expected in the next chunk.
- Generated macro consistency is critical. A one-bit shift or mask error would silently misprogram display hardware because there is no type checking around these preprocessor constants.
- Repeated blocks invite copy/paste drift. `MPCC0`-`MPCC3`, `ABM0`/`ABM1`, and perfmon 15/16 should remain layout-identical except where hardware intentionally differs.
- Several fields expose synchronization-sensitive hardware state, such as update-pending, register-lock, missed-frame clear, read-progress, and memory-power status bits. Incorrect sequencing by consumers can cause stale reads, missed updates, or frame-boundary races.
- Full-width masks using `0xFFFFFFFFL` and high-bit masks using `0x80000000L` can be problematic if downstream code stores them in signed types or shifts signed values. Register access helpers should use unsigned 32-bit arithmetic.
- Some masks encode status/clear semantics in adjacent fields, for example missed-frame and missed-frame-clear pairs. Consumers need to know whether clear bits are write-one-to-clear or have other hardware-specific behavior from register documentation outside this chunk.

## Unresolved Cross-Chunk References

- The start of `DSCL3_SCL_BLACK_OFFSET` is outside this chunk; its comment and `__SHIFT` definitions should be checked in the previous chunk.
- Earlier DSCL3 scaler/filter/LUT registers likely precede this range and provide context for the DSCL3 tail fields shown here.
- The `CM3` block begins cleanly at line 17667, but related DPP0-DPP2 or DPP4+ CM blocks are outside this chunk and may be needed to confirm instance layout consistency.
- The `ABM1_DC_ABM1_HG_RESULT_1` register begins at line 20055 but has no field definitions in this chunk; the next chunk must cover the ABM1 histogram result macros and any remaining ABM1 registers.
- Register address definitions, reset values, access permissions, and semantic descriptions are not present here. They must be sourced from matching AMD DCN address headers, generated register databases, or driver code that consumes these macros.
