## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style hardware register field mask/shift header for AMD DCN 3.6 display blocks. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by driver code to pack, unpack, set, clear, and poll display hardware registers.

Important visible register groups include:

- `HUBPRET3_*`: interrupt status/mask/type/clear bits for vblank and read-line events, plus read-line value/status fields.
- `CURSOR0_3_*`: cursor enable/configuration, surface address, size, position, hot spot, stereo, memory power, and DMDATA metadata/QoS/status registers.
- `DC_PERFMON10_*` and `DC_PERFMON11_*`: display performance counter control, state, interrupt, high/low value, run-enable, counter-off, and read-select fields.
- `CNVC_CFG0_*` / `CNVC_CFG1_*`: converter surface format, alpha plane, format conversion, color keying, alpha LUT, pre-dealpha/realpha, pre-degamma, pre-CSC matrices, and coefficient format fields.
- `CNVC_CUR0_*` / `CNVC_CUR1_*`: cursor color/conversion control within the converter path.
- `DSCL0_*` / `DSCL1_*`: scaler coefficient RAM access, scale ratios/init values, taps, overscan, output rectangles, line buffer config, memory power, OBUF control, and timing-derived blanking fields.
- `CM0_*` / `CM1_*`: color management controls, post-CSC matrices, gamut remap matrices, bias, gamma correction LUTs, PWL region programming for RAM A/B, HDR multiplier, memory power, CRC values, and debug access.
- `DPP_TOP0_*`: DPP clock/gating control, soft reset bits, CRC control, and host read throttling.

Dependencies are purely preprocessor-level: consumers must include this header along with matching DCN 3.6 register address definitions and AMD display register access helpers. The visible constants assume 32-bit register words and encode fixed hardware ABI details; there are no functions, types, includes, or runtime logic in this chunk.

Integration role: this file is part of the AMD DRM display hardware abstraction. Higher-level DPP, DSCL, CNVC, cursor, CM, HUBP/HUBPRET, and perfmon code can use these masks/shifts to construct MMIO register writes and decode reads without hard-coding bit positions inline.

Risks and caveats:

- The chunk begins and ends mid-file; the first visible line appears truncated, and the final `#define` is incomplete. Do not treat this chunk alone as a compilable header.
- These values are hardware contract data. A single incorrect mask or shift can silently corrupt display programming, color output, cursor state, perf counters, or power-management behavior.
- Many register families repeat by pipe/index (`0`, `1`, `3`, `10`, `11`). Copy/paste or generation mistakes are plausible and should be validated against the source register database, not by pattern alone.
- Some masks use high bits such as `0x80000000L`; consumers must avoid signedness surprises when combining with narrower or signed integer types.

Study notes: read names as `BLOCK_REGISTER__FIELD__SHIFT` and `BLOCK_REGISTER__FIELD_MASK`. For programming, values are typically shifted by `__SHIFT` and constrained by `_MASK`. This chunk is most useful as ABI/reference material rather than algorithmic code; the real behavior comes from the driver code that applies these definitions to MMIO reads/writes.
