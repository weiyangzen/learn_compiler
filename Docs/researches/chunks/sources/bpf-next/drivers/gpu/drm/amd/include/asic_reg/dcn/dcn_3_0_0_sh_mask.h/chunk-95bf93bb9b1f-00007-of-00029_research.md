## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h` (chunk)

This chunk is a register field mask/shift header for AMD DCN 3.0 display hardware. It contains only `#define` constants, grouped by `addressBlock`, for programming bitfields in display pipe blocks: CNVC (format/color conversion), cursor, DSCL (scaler), CM (color management), PERFMON, and DPP top control. The chunk is a partial view: it starts mid-block and ends mid-definition.

Important symbols and configuration:
- Each register field is represented as paired `__SHIFT` and `MASK` macros, e.g. `CNVC_CFG0_COLOR_KEYER_CONTROL__COLOR_KEYER_EN__SHIFT` and `_MASK`.
- `CNVC_CFG0_*` and `CNVC_CFG1_*` expose per-pipe format conversion controls: surface pixel format, alpha plane enable, channel crossbar, FP bias/scale, color keyer thresholds, 2-bit alpha LUT, pre-dealpha/realpha, pre-CSC matrices, degamma, and coefficient format selection.
- `CNVC_CUR0_*` and `CNVC_CUR1_*` define cursor enable/mode/color/floating-point scale-bias fields.
- `DSCL0_*` and `DSCL1_*` define scaler coefficient RAM access, mode/tap count, 2-tap sharpening, horizontal/vertical scale ratios and init phases, overscan, recout/MPC sizes, line-buffer format/partitioning, output buffer, and memory power controls/status.
- `CM0_*` is the densest block: post-CSC, gamut remap, GAMCOR LUTs/regions, blend gamma LUTs/regions, shaper LUTs/regions, 3D LUT, HDR multiplier, dealpha, coefficient format, and memory power control/status. The repeated `RAMA`/`RAMB` region tables suggest multi-bank LUT programming.
- `DC_PERFMON12_*` defines programmable performance counters: event selection, increment mode, stop conditions, interrupt status/ack, and high/low counter reads.
- `DPP_TOP1_*` exposes top-level DPP clock gating, soft reset, CRC capture, and host read throttling.

Dependencies and integration role:
- This header does not implement logic; it provides compile-time constants for low-level display driver code that packs register values for MMIO access.
- The `addressBlock` comments and instance suffixes (`0`, `1`, `12`) show it is integrated per hardware pipe/block instance rather than through generic enums.
- It is ABI/binary-tooling relevant in the sense that these constants must exactly match hardware bit layouts; any mismatch changes the programmed register encoding.

Risks:
- High duplication across pipe instances (`CNVC_CFG0` vs `CNVC_CFG1`, `DSCL0` vs `DSCL1`) increases the chance of selecting the wrong instance macro in calling code.
- Many fields are latched or synchronized via `*_UPDATE_PENDING`, `*_CURRENT`, and power-state/status bits; callers must respect hardware sequencing or risk stale programming.
- LUT/shaper/gamma region programming is structurally complex: multiple banks, per-channel start/end/slope/base controls, and region offset/segment fields create easy opportunities for off-by-one or bank-selection mistakes.
- Because this is purely macro-based, there is no type safety, range checking, or composition helper in the header itself.

Study notes:
- Read this file as a hardware map, not algorithmic code. The useful unit is the register group, not individual macros.
- The visible organization suggests a display-processing pipeline: CNVC -> DSCL -> CM, with cursor and top/perfmon side blocks.
- Repeated naming patterns help decode intent: `*_MODE`, `*_CURRENT`, `*_UPDATE_PENDING`, `*_MEM_PWR_*`, `*_LUT_*`, `*_REGION_*`.
- Since the chunk is partial, do not assume completeness of any block; for example `CM0` is present in detail, while `DSCL1` is truncated.
