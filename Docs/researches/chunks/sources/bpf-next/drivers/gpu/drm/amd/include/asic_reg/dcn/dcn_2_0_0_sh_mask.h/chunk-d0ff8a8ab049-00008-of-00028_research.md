## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

Purpose: this chunk is a generated register bitfield header for AMD DCN 2.0 display hardware. It defines `__SHIFT` and `__MASK` macros for programming display pipeline blocks through MMIO register helpers elsewhere in the DRM AMD driver. The visible slice is data-only: no functions, only symbolic constants.

Important symbols/configuration:
- `CM0_...` and `CM1_...`: color-management blocks for DPP instances, covering ICSC/gamut remap matrices, bias/coef format, degamma (`CM_DGAM_*`), blend gamma (`CM_BLNDGAM_*`), shaper LUTs (`CM_SHAPER_*`), HDR 3D LUT (`CM_3DLUT_*`), and memory-power state/control (`CM_MEM_PWR_*`).
- Repeated region-pair registers such as `CM*_CM_SHAPER_RAMB_REGION_12_13`, `CM1_CM_DGAM_RAMA_REGION_*`, `CM1_CM_BLNDGAM_RAMB_REGION_*`: each register packs two LUT-region descriptors using paired `LUT_OFFSET` and `NUM_SEGMENTS` fields.
- `DC_PERFMON13_*` and `DC_PERFMON14_*`: performance counter selection, run/stop modes, interrupt status/ack, and high/low counter value access for display perf monitors.
- `DPP_TOP1_*` / `DPP_TOP2_*`: top-level DPP clock gating, soft reset, CRC capture, and host read throttling.
- `CNVC_CFG1_*` / `CNVC_CFG2_*`: pixel-format selection, expansion/bypass/clamp control, FP bias/scale, color keying, and small alpha LUT programming.
- `CNVC_CUR1_*` / `CNVC_CUR2_*`: cursor enable/mode/color/FP scale-bias control.
- `DSCL1_*` / `DSCL2_*`: scaler coefficient RAM selection/data, tap counts, scale ratios, init phases, overscan, recout/MPC sizing, line-buffer config, OBUF control, and DSCL memory power control/status.

Dependencies/integration role:
- These macros are consumed by low-level register read/modify/write code in the AMD display pipeline.
- `addressBlock:` comments show hardware block partitioning and pipeline instance mapping, which matters when matching macros to register base offsets.
- The naming convention is systematic: register name, field name, then `__SHIFT`/`__MASK`; driver code typically uses both to encode/decode field values.

Risks:
- This chunk is highly repetitive and instance-indexed; using `CM0` vs `CM1`, `DPP_TOP1` vs `DPP_TOP2`, or `PERFMON13` vs `PERFMON14` incorrectly would silently program the wrong hardware pipe.
- Many programmable LUT paths expose `*_CONFIG_STATUS`, `*_UPDATE_PENDING`, or memory-power controls; callers must sequence writes correctly or read stale/inactive RAM banks.
- Region tables are packed and bit-dense; off-by-one or wrong-mask bugs can corrupt adjacent fields.
- The chunk is partial: it starts mid-definition and ends mid-`DSCL2_DSCL_MEM_PWR_CTRL`, so nearby context and completion are not visible here.

Study notes:
- Treat this file as ABI-adjacent hardware metadata: correctness is in exact bit positions, not algorithmic logic.
- The repeated `RAMA`/`RAMB` patterns imply dual-bank LUT programming schemes; compare bank-specific write-enable and config-status fields when tracing update flow.
- For reverse-engineering call sites, start from higher-level color/scaler programming paths and map writes back to these field constants by block prefix (`CM`, `CNVC`, `DSCL`, `DPP_TOP`, `DC_PERFMON`).
