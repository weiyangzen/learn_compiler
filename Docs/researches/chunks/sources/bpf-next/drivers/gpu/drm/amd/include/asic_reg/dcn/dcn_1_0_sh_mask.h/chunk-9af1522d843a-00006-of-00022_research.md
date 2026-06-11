## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

Partial-view notes for a generated-style DCN 1.0 register field header. This chunk is entirely preprocessor data: `*_SHIFT` and `*_MASK` macros for AMD display blocks. Its purpose is ABI-stable bitfield description for MMIO register programming, not executable logic.

Visible coverage is organized by `addressBlock` comments and mostly follows display-pipeline instances:
- `CURSOR3_*`: cursor plane address, size, position, hotspot, stereo offsets, destination offset, and cursor memory power control/state.
- `DC_PERFMON11_*` and `DC_PERFMON12_*`: display performance monitor counters, counter state, interrupt/status, clock/run-enable selectors, and low/high value access.
- `DPP_TOP0/1_*`, `CNVC_CFG0/1_*`, `CNVC_CUR0/1_*`, `DSCL0/1_*`, `CM0/1_*`: per-pipe Display Pipe Processor blocks for clock/reset, format conversion, cursor formatting, scaler programming, color management, LUTs, gamut/remap/color-space matrices, output dither/clamp, and memory power controls.

Important symbols/configuration patterns:
- Every field is split into `__FIELD__SHIFT` and `__FIELD_MASK`; consumers are expected to encode/decode values with shifts plus masking.
- Pipe replication is explicit: instance `0` and `1` use the same field layout with different prefixes (`DPP_TOP0_*` vs `DPP_TOP1_*`, `DSCL0_*` vs `DSCL1_*`, etc.), which matters for code generation and per-display-pipe programming loops.
- Large programmable tables are represented structurally rather than procedurally:
  - `DSCL*_SCL_*`: scaler tap RAM selection/data, tap counts, scale ratios, init phases, overscan, recout/MPC sizes, line-buffer format/partitioning.
  - `CM*_CM_IGAM_*`, `CM*_CM_DGAM_*`, `CM*_CM_RGAM_*`: input/degamma/regamma LUT control, indices/data, PWL/autofill, per-channel segmented-region descriptors.
  - `CM*_CM_*CSC*` and `CM*_CM_GAMUT_REMAP_*`: color-space conversion and gamut remap matrices exposed as packed coefficient registers.
- Power-gating hooks are pervasive: `*_MEM_PWR_CTRL` / `*_MEM_PWR_STATUS` appear for cursor, scaler/line-buffer/LUT, output buffer, and color-management memory blocks.

Dependencies and integration role:
- This header depends on external register-address definitions and MMIO read/modify/write helpers not shown here; by itself it only defines field geometry.
- It is integration glue between hardware spec and driver code: display bring-up, modeset, cursor updates, scaling/color pipeline programming, perf/debug tooling, and low-power sequencing all need these constants.
- Because names encode hardware block hierarchy (`hubp`, `dpp_top`, `cnvc`, `dscl`, `cm`, `dc_perfmon`), the header also acts as a machine-readable map of the DCN 1.0 display pipeline.

Risks visible from the chunk:
- High copy/paste risk: instance-local macros are nearly identical across pipe indices, so a wrong prefix or mixed instance use could silently target the wrong pipe.
- Bitfield misuse risk is high: many fields are densely packed, widths vary, and some masks are full-width or high-bit (`0x80000000L`) fields, so sign/width mistakes in C arithmetic are easy.
- Power/status fields and `*_UPDATE_PENDING` bits imply sequencing requirements; programming values without waiting for pending/state transitions elsewhere in the driver could cause hard-to-debug hardware issues.
- This file is effectively part of the hardware ABI; changing names or values would break downstream register programming code.

Study notes:
- Read this as data taxonomy, not logic. Group by block first (`CURSOR`, `PERFMON`, `DPP_TOP`, `CNVC`, `DSCL`, `CM`) and then by repeated pipe index.
- The richest functional area in this chunk is `CM0/CM1_*`: it exposes the full color pipeline from input gamma through CSC/gamut remap to output gamma and dither.
- The `DSCL*` section is the main scaler programming surface: tap RAM contents, ratios, init phases, line-buffer sizing, overscan, and output buffer behavior are all visible here.
- `DC_PERFMON11/12_*` suggests perfmon blocks are instantiated per display sub-block, not globally, which is useful when tracing how the driver profiles individual pipeline stages.
