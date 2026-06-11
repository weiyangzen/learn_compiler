## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

This chunk is a generated register-offset catalog for DCE 12.0 display hardware. It does not implement logic; it binds symbolic MMIO register names to numeric offsets plus a `*_BASE_IDX` selector. The chunk starts mid-entry, then covers display pipe instances centered on `2`, `3`, `4`, and the beginning of `5`.

- Purpose: provide compile-time constants for display engine programming, so driver code can address the right register for each hardware block and pipe instance.
- Visible structure: repeated `#define mm... 0x....` and matching `#define mm..._BASE_IDX 2`, grouped by `// addressBlock:` comments and per-block base address comments.
- Important symbol families:
  - `mmDCP2_*`, `mmDCP3_*`, `mmDCP4_*`, `mmDCP5_*`: display controller pipe registers for graphics surfaces, flip/update control, gamma/degamma/regamma, LUT access, CSC/gamut remap, cursor, CRC, DVMM/PTE, XDMA underflow detection, stereo, and surface counters.
  - `mmLB{2,3,4}_*`: line-buffer registers for format, buffer urgency/status, vline/vblank tracking, keyer, MVP/AFR controls.
  - `mmDCFE{2,3,4}_*`: front-end clock/reset/memory power/flush controls.
  - `mmDC_PERFMON{5,6,7}_*`: performance monitor counter/control registers.
  - `mmDMIF_PG{2,3,4}_*`: pipe arbitration, watermark, urgency, stutter, low-power, repeater, DVMM status.
  - `mmSCL{2,3,4}_*`: scaler coefficient RAM, tap/filter, viewport, overscan, update, mode-change detection.
  - `mmBLND{2,3,4}_*`: blender control/update/underflow/update-lock.
  - `mmCRTC{2,3,4}_*`: timing generation, sync, blanking, interlace, counters, snapshot, interrupts, CRC windows, stereo, DRR/GSL/static-screen control.
  - `mmFMT{2,3,4}_*`: formatter clamp, dither, bit depth, CRC, stereo, 4:2:0 timing.
- Configuration pattern: instance replication is encoded in names rather than macros over an index. Base comments show the per-pipe address stride progression: blocks for pipe 2 are rooted at `0x1000`, pipe 3 at `0x1800`, pipe 4 at `0x2000`, pipe 5 at `0x2800`. Perfmon blocks use distinct higher bases (`0x2938`, `0x3138`, `0x3938` in this chunk).
- Dependencies: this header depends only on the C preprocessor, but operationally it is meant to be paired with driver MMIO access code and, typically, matching field-mask/shift definitions from related ASIC headers.
- Integration role: it is ABI-like within the driver source tree. Any code programming scanout, scaling, cursor, color pipeline, interrupts, power gating, or timing for these DCE instances will use these constants as the authoritative register map.
- Risks:
  - Wrong offset or wrong pipe instance macro would program the wrong hardware block silently.
  - Repetition across `2/3/4/5` increases copy/paste or generation-drift risk.
  - `*_BASE_IDX` is uniformly `2` in this chunk; callers must understand what that index means in the surrounding register access framework.
  - The chunk begins mid-definition and ends mid-definition, so local review should not assume completeness.
- Study notes:
  - Read by block, not linearly: `DCP -> LB -> DCFE -> PERFMON -> DMIF_PG -> SCL -> BLND -> CRTC -> FMT`, then repeated for the next pipe.
  - `DCP*` is the densest block and contains most color, surface, cursor, and flip-related registers.
  - `CRTC*` holds timing/interrupt/debug state and is the clearest place to map display timing behavior.
  - `SCL*`, `FMT*`, and `BLND*` separate scaling, output formatting, and composition responsibilities cleanly.
