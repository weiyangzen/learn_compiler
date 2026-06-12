# Chunk Research: chunk_76a92cde88a6_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 12331-14852

## Scope

This chunk is a generated AMD DCN 3.0.2 register bitfield header slice. It contains only C preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, executable control flow, or storage definitions. The exported API surface is the macro naming contract consumed by AMD display driver code through register access helpers.

The chunk starts inside the `HUBPRET3_HUBPRET_MEM_PWR_CTRL` mask group and ends inside the `CM0_CM_BLNDGAM_RAMA_REGION_6_7` group, so both boundaries require adjacent chunks to reconstruct complete register groups.

## APIs and Macro Families

- `HUBPRET3_*` continues pipe 3 HUBPRET masks for memory power status, read-line windows, vblank/read-line interrupts, current read-line value, and read-line status. These macros expose fields such as `DET_MEM_PWR_STATE`, `DMROB_MEM_PWR_STATE`, `PIXCDC_MEM_PWR_STATE`, `PIPE_READ_LINE*_START/END`, interrupt mask/type/clear/status bits, and vblank/read-line inside/outside indicators.
- `CURSOR0_3_*` defines cursor plane 0 fields for pipe 3: cursor enable/mode/pitch/2x magnify, TMZ/snoop/system memory attributes, surface address low/high halves, dimensions, position, hot spot, stereo offsets, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data.
- `DC_PERFMON9_*` exposes display performance monitor 9 controls and counter registers, including event selection, counter source/value selection, increment/run modes, interrupt and active state bits, state vector fields, perfmon enable/mode/clear/status controls, current value interrupt status fields, and high/low counter value words.
- `HUBP4_*` begins the hub pipe 4 register set. It covers surface format/rotation/mirroring/alpha-plane enable, address and tiling layout, primary/secondary viewport start and dimensions for luma and chroma, request-size grouping, hub pipe enable/blanking/underflow/timeout state, clock gating and clock-on status, VM page size, and DCFCLK/DPPCLK measurement windows.
- `HUBPREQ4_*` defines pipe 4 request-side surface and VM programming: surface pitch, VMID, primary/secondary luma and chroma surface and metadata addresses, surface control/flip control/flip interrupts, current and earliest in-use addresses, expansion mode, TTU/QoS watermarks, per-surface and per-cursor request delivery timing, DMDATA VM status, system aperture and L1 TLB controls, blank/destination/prefetch timing, vblank/flip/nominal memory timing parameters, per-line delivery timing, cursor request settings, ref-to-pixel frequency ratio, DRQ limit, and request-memory power control/status.
- `HUBPRET4_*` mirrors the pipe 3 HUBPRET read-line and memory-power interface for pipe 4, including crossbar source selection, DET/DMROB/PIXCDC power fields, read-line window programming, vblank/read-line interrupt bits, read-line value, and line status.
- `CURSOR0_4_*` mirrors the pipe 3 cursor/DMDATA macro set for pipe 4.
- `DC_PERFMON10_*` mirrors the perfmon 9 controls for display performance monitor 10.
- `DPP_TOP0_*` defines DPP top-level control for DPP 0: clock enable/gating/test-clock select, soft reset controls for CNVC/DSCL/CM/OBUF blocks, DPP CRC value/control fields, and host-read rate control.
- `CNVC_CFG0_*` covers the DPP 0 converter configuration: input pixel format and alpha plane enable, format expansion/conversion/bypass/crossbar/clamp/update status, floating-point bias/scale fields, color key thresholds for alpha/R/G/B, 2-bit alpha LUT, pre-dealpha, pre-CSC mode and matrix registers for both active banks, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0_*` defines DPP-side cursor conversion fields for cursor 0 control, cursor colors, and cursor floating-point scale/bias.
- `DSCL0_*` defines DPP 0 scaler and line-buffer fields: coefficient RAM tap selection/data, scaler mode and taps, 2-tap sharpness controls, manual replicate factors, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom fields, black color, scaler update/autocal, overscan, OTG blanking, recout/MPC sizes, line-buffer format/memory partitioning/counters, DSCL memory power/status, and output-buffer control/memory power.
- `CM0_*` defines DPP 0 color-management fields. The covered set includes CM bypass/update state, post-CSC control and matrix banks, gamut remap control and matrix banks, bias fields, gamma-correction control and LUT programming, GAMCOR RAM A/B PWL start/end/slope/base/offset/region layout, blend-gamma control and LUT programming, and the start of BLNDGAM RAM A region layout.

All macros follow the local pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset within a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask, usually with an `L` suffix.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is in consumers that include this header and pass these macros to generated register helper layers, commonly to read, write, mask, shift, poll, or clear hardware register fields. Several macro groups imply operational sequences that must be implemented elsewhere:

- surface programming uses format, tiling, viewport, address, and flip-control fields before flip/in-use status can be trusted;
- request delivery and QoS programming uses TTU, prefetch, vblank, flip, and nominal timing fields together;
- cursor programming uses address, size, position, hot spot, memory attributes, and enable bits together;
- performance monitoring uses counter/perfmon controls before reading high/low value registers or current-value interrupt status;
- DPP color/scaler programming likely stages matrix/LUT/region values, then observes update-current or update-pending fields in surrounding code.

## State and Hardware Semantics

The macros encode hardware state fields but hold no state themselves. Visible state categories include:

- memory-power control and status for HUBPRET, HUBPREQ, cursor, DSCL line-buffer/LUT banks, and OBUF memories;
- pipe read-line and vblank status, including interrupt masks, clear bits, raw status, and latched interrupt status;
- cursor and DMDATA memory addresses with memory attribute bits (`TMZ`, `SNOOP`, `SYSTEM`) and underflow/done flags;
- hub pipe blanking, disable, no-outstanding-request, timeout, and underflow status/clear fields;
- VM and request status for DMDATA VM faults, underflow, late, and done bits;
- scaler update, autocal, geometry, line-buffer partitioning, and output-buffer status fields;
- color-management mode/current-mode fields plus LUT and PWL region programming state.

Many register pairs split 64-bit or composite values into low/high 32-bit registers or luma/chroma variants. Examples include surface addresses, metadata addresses, cursor/DMDATA addresses, primary/secondary viewports, and paired matrix coefficients.

## Dependencies

This chunk depends on the rest of `dcn_3_0_2_sh_mask.h` for surrounding macro groups and for other DCN 3.0.2 blocks not visible here. It also depends on matching address-definition headers for the same ASIC/register generation, because these macros provide only shifts and masks, not register addresses.

Expected consumers are AMD DRM display code under `drivers/gpu/drm/amd/display/`, especially generated or hand-written register translation tables that pair address macros with these `__SHIFT` and `_MASK` constants. The macro names must match the register field names expected by those tables and by helper macros such as field update/read wrappers in the AMD display stack.

The hardware dependencies are AMD DCN 3.0.2 display blocks: HUBP/HUBPREQ/HUBPRET pipes, cursor blocks, DC perfmon counters, DPP top, CNVC, DSCL, OBUF, and CM color-management sub-blocks.

## Risks and Fragility

- Because this is generated hardware metadata, any typo or mismatched mask/shift silently misprograms MMIO fields. The compiler will generally not detect a wrong bit position if the macro name is still valid.
- Register groups often have repeated patterns across pipe instances (`3`, `4`, perfmon `9`, `10`) and color RAM banks (`RAMA`, `RAMB`). Copy-generation errors can be hard to spot by review.
- Several masks occupy high bits, including `0x80000000L` and `0xFFFF0000L`. Consumers must use unsigned or appropriately widened arithmetic when composing values to avoid signedness surprises on platforms where `long` width or signed conversion matters.
- Clear/status fields share registers in multiple places, such as interrupt clear bits, underflow clears, timeout clears, and VM fault clears. Read-modify-write code must preserve unrelated fields and respect write-one-to-clear semantics where the hardware defines them.
- The chunk contains many luma/chroma, primary/secondary, A/B bank, and current/programmed mode pairs. Using the wrong variant can produce display corruption that is hard to trace back to a macro selection mistake.
- The visible region tables for GAMCOR and BLNDGAM PWL programming repeat paired regions with fixed offset and segment masks. Partial or out-of-order programming by consumers can corrupt LUT/curve state.

## Unresolved Cross-Chunk References

- The first eight lines are only the tail of `HUBPRET3_HUBPRET_MEM_PWR_CTRL`; the corresponding `__SHIFT` fields and comment header are in the previous chunk.
- The preceding `HUBPREQ3_*` section and the start of HUBPRET3 are outside this range, so the merged report should connect pipe 3 request-side timing/power fields with the pipe 3 return/read-line fields here.
- The chunk ends at `CM0_CM_BLNDGAM_RAMA_REGION_6_7__CM_BLNDGAM_RAMA_EXP_REGION6_LUT_OFFSET_MASK`; the remaining masks for region 6/7 and later BLNDGAM RAM A/B regions must come from the next chunk.
- Address macros for all registers are not present in this `*_sh_mask.h` chunk. The merged file-level research should reference companion `dcn_3_0_2_offset.h`/register address material if it is in scope elsewhere.
- Semantic enumerations for field values, such as pixel formats, tiling modes, QoS modes, color modes, cursor modes, and perfmon event IDs, are not defined in this visible slice. Consumers or adjacent generated headers provide those meanings.
