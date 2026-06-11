## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 3.0.0 display hardware. It contains only `#define` constants for register field `__SHIFT` and `__MASK` values, grouped by hardware `addressBlock` comments. Its purpose is to give driver code exact encodings for programming display pipeline registers without hardcoding bit positions in logic.

Important visible groups:
- `DSCL1_*` and `DSCL2_*`: scaler/display line buffer controls, coefficient RAM programming, tap counts, scale ratios, init phases, overscan/recout sizing, OBUF, and memory power state control.
- `CM1_*` and start of `CM2_*`: color-management blocks including post-CSC, gamut remap, gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper LUTs, HDR multiplier, 3D LUT programming, coefficient formats, dealpha/realpha, and memory power gating/status.
- `DC_PERFMON13_*`: perf counter selection, run/stop conditions, interrupt status/ack, high/low counter value access.
- `DPP_TOP2_*`: top-level DPP clock gating, soft reset, CRC capture, host read throttling.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: pixel-format conversion, format crossbar/clamp, FP scale/bias, color keying, pre-CSC/degamma/dealpha/realpha, and cursor control/color.
- All fields follow a strict naming scheme: `<REG>__<FIELD>__SHIFT` and `<REG>__<FIELD>_MASK`, enabling packing/unpacking by generic MMIO helpers.

Dependencies and integration role:
- This header is data, not behavior: it is meant to be included by DCN/DRM driver code that reads/writes MMIO registers for DPP, DSCL, CNVC, CM, and perfmon blocks.
- It pairs conceptually with register-offset headers and register access macros/functions elsewhere in the AMD display stack; the masks/shifts here are the hardware-facing contract.
- Repeated instance prefixes (`1`, `2`, `13`) show per-pipe/per-block specialization rather than reusable structs or enums.

Risks:
- Any wrong mask/shift here directly misprograms hardware; this is effectively ABI-level for the ASIC register interface.
- The file is highly repetitive across instances (`DSCL1` vs `DSCL2`, `CM1` vs `CM2`), so generation/copy errors are a major maintenance risk.
- Power-control/status fields (`*_MEM_PWR_*`) and `*_UPDATE_PENDING` bits imply sequencing hazards: callers must observe state transitions correctly.
- Large LUT/shaper/gamma regions use many offset/segment fields; off-by-one or width mistakes would be hard to debug.
- This chunk is partial and ends mid-`CM2_CM_GAMCOR_RAMA_REGION_0_1`, so any assessment of CM2 completeness is intentionally incomplete.

Study notes:
- Read by block, not linearly: `addressBlock` comments are the real structure.
- Treat `SHIFT`/`MASK` pairs as the authoritative bitfield schema for each register.
- The most semantically dense areas in this chunk are color pipeline programming (`CM*`, `CNVC_CFG2_*`) and scaler configuration (`DSCL2_*`), which likely matter most for feature behavior.
- `DC_PERFMON13_*` is useful for observability/debug tooling rather than display output configuration.
