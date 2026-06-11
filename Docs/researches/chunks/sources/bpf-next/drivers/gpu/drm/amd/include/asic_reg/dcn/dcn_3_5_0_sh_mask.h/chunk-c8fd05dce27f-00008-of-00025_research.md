## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a partial view of an AMD DCN 3.5 register shift/mask header. It defines preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used to pack, unpack, and update display hardware registers. There are no functions, structs, or executable control flow here; the file is hardware ABI data consumed by driver code elsewhere.

Important visible register groups include:

- `CURSOR0_3_DMDATA_*`: cursor Display Metadata controls, QoS, status, software update, and data fields.
- `DC_PERFMON9_*`, `DC_PERFMON10_*`, `DC_PERFMON11_*`: display performance monitor counter control, state, interrupt/status, high/low value fields.
- `DPP_TOP0_*` and `DPP_TOP1_*`: Display Pipe Processor top-level clock gating, soft reset, CRC, and host-read controls.
- `CNVC_CFG0_*` and `CNVC_CFG1_*`: converter configuration for pixel format, format control, color keying, alpha LUTs, pre-CSC matrices, degamma, dealpha, realpha, coefficient format.
- `CNVC_CUR0_*` and `CNVC_CUR1_*`: cursor enable/mode/color/floating-point scale-bias fields.
- `DSCL0_*` and `DSCL1_*`: display scaler coefficient RAM, scaling ratios, filter initialization, overscan, recout/MPC sizes, line-buffer memory, power control/status, and output buffer controls.
- `CM0_*` and `CM1_*`: color management bypass/update, post-CSC, gamut remap, gamma correction LUT/RAM A/RAM B regions, HDR multiplier, memory power, dealpha, and coefficient format.

The constants follow a consistent naming scheme: `<REGISTER>__<FIELD>__SHIFT` gives the field’s low bit, while `<REGISTER>__<FIELD>_MASK` gives the full field mask. Many masks are full-width or packed halfword fields, such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x0000FFFFL`. Repeated blocks for instance `0` and `1` are structurally near-identical, suggesting per-pipe/per-DPP register instances.

Dependencies are entirely preprocessor-level: downstream C code must include this header alongside matching register address headers and use these symbols with register read/modify/write helpers. The `L` suffix on masks matters for C integer typing, especially for high-bit masks like `0x80000000L` and `0xE0000000L`.

Risks are typical for generated hardware register headers: a wrong shift or mask silently writes the wrong hardware bits, duplicated instance blocks can drift, and partial-field writes require correct read-modify-write handling to avoid clobbering adjacent fields. This chunk also starts and ends mid-file, so include guards, generation metadata, and the completion of `DC_PERFMON11_*` are not visible.

Study notes: treat this file as source-of-truth register layout data, not logic. When tracing behavior, search for these macro names in driver code to find the actual programming sequences. The most relevant conceptual areas in this chunk are display metadata/cursor handling, scaler setup, color conversion/gamma programming, performance counters, and display pipe power/clock/reset controls.
