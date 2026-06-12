# Chunk Research: chunk_01456c2b48de_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 12318-14832

## Scope

This chunk is a generated DCN 2.1 register field mask/shift header slice. It contains only preprocessor `#define` constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) of display-controller registers. There are no functions, structs, enums, executable statements, or local storage definitions in the requested range.

The range starts in the tail of the `HUBPREQ3_CURSOR_SETTINGS` field definitions and continues through HUBPRET3, cursor, perfmon, DPP0, CNVC0, DSCL0, CM0, DPP1, CNVC1, and the beginning of DSCL1. It ends inside `DSCL1_SCL_HORZ_FILTER_INIT`, so both the first and last logical register groups are split across chunk boundaries.

## APIs And Data Defined

- Defines 2,122 macros in this slice: 1,060 `__SHIFT` constants and 1,062 `_MASK` constants.
- The exported API surface is the macro naming contract used by AMDGPU DCN register access helpers: `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- The visible prefixes are `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, `DC_PERFMON10`, `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, `DC_PERFMON11`, `DPP_TOP1`, `CNVC_CFG1`, `CNVC_CUR1`, and the first DSCL1 scaler fields.
- HUBPREQ3 coverage includes ref-clock to pixel-clock scaling, DRQ delta limits, request-side memory power controls/status for DPTE, MPTE, META, and PDE memories, vblank VM request timing, flip VM/PTE/META timing, and the tail of cursor delivery settings.
- HUBPRET3 coverage includes hubpret control, DET/DMROB/PIXCDC memory power control/status, read-line programming, read-line value/status reporting, and vblank/read-line interrupt masks, types, clears, and statuses.
- `CURSOR0_3` coverage defines cursor enable/mode/TMZ/snoop/system/pitch/rotation bypass/lines-per-chunk/perfmon fields, cursor surface address high/low fields, size, position, hot spot, stereo control, destination offset, cursor memory power, and DM data address/control/QoS/status/software-data fields.
- `DC_PERFMON10` and `DC_PERFMON11` define performance-counter selector, clear, state, test/debug, overflow, interrupt, high/low counter, and current-value fields for hubp-side and DPP-side perfmon blocks.
- `DPP_TOP0` and `DPP_TOP1` define DPP control bits for DPG enable, alpha mode, cursor enable, dither, channel component mapping, global alpha, soft reset, CRC values/control, and host-read throttling.
- `CNVC_CFG0/1` define surface pixel format, format expansion/conversion, alpha, bypass, clamp, update-pending, floating-point bias/scale for RGB, color-key low/high thresholds, and 2-bit alpha LUT fields.
- `CNVC_CUR0/1` define cursor compositor control, cursor colors, and cursor FP scale/bias fields.
- `DSCL0` defines scaler coefficient RAM selection/data, scaler mode, tap control, two-tap hardcode/sharpness, manual replication, horizontal/vertical luma/chroma scale ratios and inits, black offset, update/autocal, overscan, OTG blanking, recout and MPC dimensions, line-buffer data/memory controls, memory power controls/status, and output-buffer controls.
- `CM0` is the largest visible block. It defines color-management controls for input CSC, gamut remap, degamma LUT/RAM A/RAM B, blend gamma LUT/RAM A/RAM B, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT/RAM A/RAM B, 3D LUT mode/index/data/read-write control/output normalization and offsets, and CM test/debug access.
- `DSCL1` begins with coefficient RAM fields, scaler mode, tap control, two-tap controls, manual replication, horizontal scale ratio, and the first three visible fields of horizontal filter init.

## Control Flow

There is no C control flow in this chunk. The macros are compile-time constants that downstream driver code uses when composing masked register reads and writes.

The implicit runtime flow is hardware programming outside this header:

- DCN resource initialization selects the DCN 2.1 register, mask, and shift tables for the ASIC.
- Register access macros combine the offset definitions from companion headers with these field masks and shifts.
- Display programming paths write fields for hub request/return timing, cursor address and format setup, DPP top configuration, scaler coefficients and viewport geometry, color-management LUTs and matrices, memory power gating, interrupts, and perfmon counters.
- Hardware state changes in MMIO blocks after those external writes; this header only supplies bitfield layout constants.

## State And Data Effects

- This slice directly mutates no C or hardware state; it only defines preprocessor names.
- Indirect state impact is high because these constants define how external code packs and unpacks hardware register fields. A wrong mask or shift can target the wrong bits while still compiling cleanly.
- State represented by the fields includes memory power force/disable/status bits, cursor memory and DM data addresses, interrupt clear/status bits, scaler ratios and filter phases, line-buffer and output-buffer controls, color pipeline matrices/LUT segments, 3D LUT data paths, CRC selection, and perfmon counter state.
- Repeated instance suffixes encode hardware instance identity. For example, `DPP_TOP0` and `DPP_TOP1` expose equivalent conceptual fields for different DPP instances, while `DC_PERFMON10` and `DC_PERFMON11` represent distinct performance-monitor blocks.
- Many fields are paired low/high, start/end, luma/chroma, RGB/channel, RAMA/RAMB, or active/current-status variants. Consumers rely on these pairings when programming multi-register hardware sequences.

## Dependencies

- Depends on C preprocessor inclusion by AMDGPU DCN 2.1 display driver code and generated register-table headers.
- Depends on companion offset headers, especially the matching DCN 2.1 register offset file, because this header supplies field layout but not register addresses.
- Depends on register access helpers elsewhere in the AMDGPU driver that conventionally consume `mask_sh` structs or `REG_FIELD` style macros derived from these names.
- Depends on AMD hardware register documentation or generation inputs for authoritative bit positions, legal field widths, and semantic values; this chunk only exposes numeric masks and shifts.
- Related generated DCN mask/shift headers for other ASIC generations may have similar names but are not interchangeable with this DCN 2.1 file.

## Risks And Invariants

- The header is generated and should be treated as an ABI-like hardware map. Manual edits can break display bring-up, color processing, cursor composition, scaling, power management, interrupts, or performance monitoring.
- Each field needs a consistent `__SHIFT` and `_MASK` pair. Missing, duplicated, or mismatched pairs can make register updates corrupt adjacent fields.
- Multi-bit masks encode field width; external code may not independently validate value ranges before shifting. Incorrect masks can silently truncate or leak bits.
- Write-one-to-clear or status-like fields, such as HUBPRET interrupt clear/status and perfmon overflow/interrupt fields, are particularly sensitive because a wrong field definition can lose interrupts or clear unrelated status.
- Address and size fields for cursor surfaces and DM data affect hardware reads from memory. Incorrect bit definitions can produce bad addresses, corrupted cursor display, or memory fault behavior.
- DSCL scale/init/tap fields and CM LUT/matrix/region fields are precision-sensitive. Small bitfield errors can cause visible scaling artifacts, color errors, or invalid LUT programming without obvious compile-time symptoms.
- The chunk is not logically closed: it begins after the `HUBPREQ3_CURSOR_SETTINGS` shifts and before the matching masks are complete, and it ends before the rest of DSCL1. Any per-block analysis must be merged with adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 12318 contain the earlier `HUBPREQ3_CURSOR_SETTINGS` fields and additional HUBPREQ3 nominal/per-line timing fields that contextualize the visible tail.
- Lines after 14832 contain the rest of `DSCL1_SCL_HORZ_FILTER_INIT` and the remaining DSCL1 scaler, line-buffer, output-buffer, CM1, and later DPP instance definitions.
- Register offsets and base indices are not in this mask/shift header; they must be resolved in the matching DCN 2.1 offset header.
- Legal enumerated values for fields such as cursor mode, DPP alpha mode, scaler mode, CRC source, color-key mode, memory power states, and LUT modes are not defined in this chunk.
- Actual call sites and programming order are outside the chunk, so runtime sequencing for cursor updates, scaler updates, color LUT programming, memory power gating, interrupt handling, and perfmon reads must be resolved in AMDGPU DC source files.
