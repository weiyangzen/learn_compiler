## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

Partial auto-generated register-field header for AMD DCN 1.0 display hardware. This chunk is entirely `#define` data: per-register `__SHIFT` and `__MASK` constants used to pack/unpack MMIO bitfields. The visible span starts mid-definition and ends mid-definition, so it is not a complete view of the file.

- **Purpose:** Provide compile-time bitfield metadata for several display pipeline blocks: `DSCL3` scaler/output buffer registers, `CM3` color-management registers, `DC_PERFMON15/16` performance-monitor blocks, `MPCC0..3` multipipe compositor instances, `MPC_*` compositor/global config, and `ABM0/1` adaptive backlight management blocks.
- **Important symbols/configuration:**
  - `DSCL3_*` covers scaler geometry, line-buffer format/memory, power control/status, overscan, recout/MPC sizing, and output buffer settings.
  - `CM3_*` is dense color-pipeline programming: input/output CSC matrices, gamut remap, IGAM/DGAM/RGAM LUT control/data, bias/scale, clamp/denorm/dither, HDR multiplier, and memory power state.
  - `DC_PERFMON15_*` and `DC_PERFMON16_*` define event selection, counter modes, interrupt/status bits, and 64-bit value readout layout.
  - `MPCC[0-3]_*` repeats per-instance compositor controls: topology selection, blending mode, alpha/gain, stereo mode, offsets/background color, stall/exception status.
  - `MPC_*` config block adds soft reset, CRC capture, output muxing, bypass background, stall grace window, and several vupdate-lock registers.
  - `ABM0_*` and `ABM1_*` expose PWM/backlight levels, ABM enable/source select, ACE tuning tables, histogram/luma statistics, sampling cadence, register locks, and readback state.
- **Dependencies:** No functions or types are visible here; consumers depend only on the C preprocessor. Integration is by matching these macros with register access code elsewhere that writes the corresponding hardware registers named in comments like `// addressBlock: ...`.
- **Integration role:** This header is ABI-adjacent hardware description. Any driver code configuring display scaling, color transforms/LUTs, compositor blending, perf counters, CRC capture, or adaptive backlight on DCN 1.0 likely uses these constants to build register values without hardcoding bit positions.
- **Risks:**
  - The file is highly repetitive and appears generated; manual edits would be error-prone.
  - Cross-instance duplication (`MPCC0..3`, `ABM0..1`, `PERFMON15/16`) invites copy/paste misuse if caller picks the wrong instance family.
  - Some generated names are awkward and easy to misuse, e.g. `CM3_CM_IGAM_LUT_RW_CONTROL__CM_IGAM_LUT_WRITE_EN_MASK__SHIFT` and matching `...MASK_MASK`, where the field name itself contains `_MASK`.
  - Mid-chunk truncation means surrounding register families or related comments may be missing; do not assume completeness from this slice.
- **Study notes:**
  - Read each block as `REGISTER__FIELD__SHIFT/MASK`; comments delimit register groupings.
  - Repeated `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, and `*_READBACK_DB_REG_VALUE_EN` bits suggest double-buffered, frame-synchronized programming semantics.
  - `RAMA`/`RAMB` LUT region tables in `DGAM`/`RGAM` show piecewise-linear gamma hardware with per-region offsets, segment counts, slopes, and endpoints.
  - `MPC_CRC_*`, `MPCC_STATUS`, and `DC_PERFMON*` macros are likely useful observability/debug entry points when tracing display-pipeline behavior.
