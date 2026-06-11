## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible region covers display pipe instances `DPP1`, `DPP2`, and `DPP3` across converter (`CNVC`), cursor, scaler (`DSCL`), color management (`CM`), DPP top control, CRC, memory power, and DC perfmon blocks.

Important symbols are consistently named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Most fields are 32-bit register bit slices with hex masks ending in `L`. Repeated register families include `CNVC_CFG{2,3}_*`, `CNVC_CUR{2,3}_*`, `DSCL{2,3}_*`, `CM{2,3}_*`, `DPP_TOP{1,2}_*`, and `DC_PERFMON{12,13}_*`. The chunk begins with the tail of `CM1_CM_GAMCOR_RAMB_REGION_*` and ends mid-definition in `CM3_CM_GAMCOR_RAMB_REGION_14_15`, so it is only a partial view.

The definitions map hardware register layout for:

- Gamma correction LUTs and piecewise-linear regions: `CM*_CM_GAMCOR_*`, including RAMA/RAMB start, slope, base, end, offset, region LUT offsets, and segment counts.
- Color transforms: pre/post CSC matrices, gamut remap matrices, bias fields, coefficient format selectors.
- Pixel conversion and alpha handling: `CNVC_*_SURFACE_PIXEL_FORMAT`, `FORMAT_CONTROL`, `PRE_DEALPHA`, `PRE_REALPHA`, `PRE_DEGAM`, alpha LUTs, color keyer bounds.
- Scaling: scaler coefficient RAM selection/data, tap counts, filter ratios/init values, overscan, recout/MPC sizes, line-buffer memory settings.
- Clock/reset/debug/performance: DPP clock gates, soft resets, CRC controls/values, perf counter controls/state/value registers.
- Memory power controls/status for gamma, DSCL LUT/LB groups, and OBUF.

Dependencies are implicit: consumers must pair these masks/shifts with matching register address definitions from adjacent ASIC register headers. The header itself has no includes, types, functions, or build logic in the visible chunk.

Integration role: this file is ABI/binary-tooling relevant because these constants encode exact hardware bit positions. Driver register access helpers likely use them to compose, mask, and decode MMIO values for DCN 3.6 display hardware. Any mismatch between mask and shift would cause incorrect hardware programming.

Risks and study notes:

- The file is highly repetitive; copy-generation errors are the main risk, especially between pipe instances `2` and `3` or RAMA/RAMB blocks.
- Many masks use full high bits such as `0xFFFF0000L`, `0xE0000000L`, and `0x80000000L`; signedness assumptions matter if consumed outside normal unsigned register helpers.
- Some fields represent status or pending bits, such as `*_UPDATE_PENDING`, `*_CURRENT`, `*_STATE`, and interrupt status/ack fields, so read/write semantics cannot be inferred from the mask alone.
- The visible chunk should be studied as register metadata, not behavior. To understand behavior, look for call sites using these names with register write/read macros and the corresponding register address header.
