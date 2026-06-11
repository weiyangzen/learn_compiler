## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`

This chunk is a generated register bitfield header for AMD DCN 2.0.1 display hardware. It defines `__SHIFT` and `_MASK` macros for MMIO register fields, so driver code can pack/unpack register values without hardcoding bit positions. The visible portion covers multiple display pipeline instances and sub-blocks rather than executable logic.

Purpose and integration role:
- It serves as the low-level ABI contract between DRM/AMDGPU display code and hardware registers.
- The `addressBlock:` comments show the register grouping hierarchy: color management (`CM0`, `CM1`), DPP top control (`DPP_TOP1`, `DPP_TOP2`), pixel format conversion (`CNVC_CFG1/2`), cursor (`CNVC_CUR1/2`), and scaler (`DSCL1/2`).
- The repeated `1`/`2` suffixes indicate per-pipe replicated register layouts; consumers can program different display pipes with the same field semantics but different register namespaces.

Important symbols/configuration visible here:
- Color-management LUT programming dominates the chunk: `CM*_CM_DGAM_*`, `CM*_CM_BLNDGAM_*`, `CM*_CM_SHAPER_*`, and `CM*_CM_3DLUT_*`.
- Piecewise-LUT region tables are encoded through many `RAMA`/`RAMB` region macros such as `..._REGION_0_1`, `..._REGION_32_33`, with paired `LUT_OFFSET` and `NUM_SEGMENTS` fields. These define segmented transfer-function layouts rather than raw LUT samples alone.
- LUT/data-path control fields include mode, index, data, write-enable, write-select, and config-status bits, e.g. `CM1_CM_BLNDGAM_LUT_WRITE_EN_MASK__CM_BLNDGAM_CONFIG_STATUS_MASK`.
- Power-gating/status macros appear for shared, blend-gamma, shaper, HDR3DLUT, line-buffer, LUT, and output-buffer memories: `CM*_CM_MEM_PWR_*`, `DSCL1_DSCL_MEM_PWR_*`, `DSCL1_OBUF_MEM_PWR_*`.
- DPP control/observability fields include clock gates, soft reset, CRC capture, and host-read rate control: `DPP_TOP*_DPP_CONTROL`, `DPP_TOP*_DPP_SOFT_RESET`, `DPP_TOP*_DPP_CRC_CTRL`.
- Converter/cursor/scaler configuration includes pixel-format selection, alpha handling, color keying, cursor mode/colors, scaler tap/coefficient RAM, scale ratios, init phases, overscan, recout size, MPC size, and line-buffer partitioning.

Dependencies:
- These macros depend on matching register-address definitions elsewhere; this file only supplies bit positions and masks.
- They are meant to be combined with standard driver read/modify/write helpers and register-value composition macros/functions.
- The naming implies tight coupling to DCN 2.0.1 hardware layout; reuse across ASIC generations would be unsafe unless the namespace matches exactly.

Risks:
- The file is highly repetitive; the main maintenance hazard is selecting the wrong instance/block macro (`CM0` vs `CM1`, `DSCL1` vs `DSCL2`, `RAMA` vs `RAMB`).
- Masks/shifts provide no range checking; callers must pre-validate values before shifting into narrow fields like `NUM_SEGMENTS`, `LUT_OFFSET`, or tap counts.
- Several blocks expose `UPDATE_PENDING` / `CONFIG_STATUS` bits, so programming likely requires sequencing and polling discipline; this header does not encode those rules.
- Because the chunk is partial, some register families start or end mid-series, so any study of complete programming flow needs adjacent chunks for full register coverage.

Study notes:
- Treat the file as a hardware schema, not business logic.
- Read it by subsystem: first DPP top/reset/CRC, then CNVC format conversion, then DSCL scaling, then CM LUT/shaper/3DLUT.
- The repeated region macros suggest the hardware uses segmented transfer curves with separate endpoint/slope/base registers plus LUT-backed expansion regions; understanding those families is key to decoding gamma/shaper programming paths.
- When tracing driver behavior, search for writes to the visible register family prefixes and map each write through the corresponding `__SHIFT`/`_MASK` pair here.
