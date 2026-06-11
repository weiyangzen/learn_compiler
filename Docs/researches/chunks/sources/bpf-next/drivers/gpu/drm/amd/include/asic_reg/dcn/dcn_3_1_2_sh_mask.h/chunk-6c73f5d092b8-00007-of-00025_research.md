## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h` (chunk)

This chunk is a generated register-field mask header for AMD DCN 3.1.2 display hardware. It defines `__SHIFT` and `_MASK` macros only; no executable logic is present. The visible portion mostly covers DPP color-management, conversion, scaler, CRC/debug, and perf-monitor register layouts, and serves as the bitfield contract used by MMIO programming code elsewhere.

Important visible symbol groups:
- `CM0_*` and later `CM1_*`: color-management blocks for two instances. The chunk heavily covers gamma/blend-gamma/shaper/3D LUT programming:
  - region programming tables such as `*_RAMA_REGION_*` and `*_RAMB_REGION_*` encode per-region LUT offsets and segment counts,
  - start/end/base/slope controls such as `*_START_CNTL_*`, `*_END_CNTL*`, `*_OFFSET_*`,
  - LUT access controls such as `*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`,
  - mode/state/power controls such as `CM*_CM_CONTROL`, `*_MODE_CURRENT`, `*_MEM_PWR_CTRL`, `*_MEM_PWR_STATUS`, `CM*_CM_3DLUT_*`, `CM*_CM_SHAPER_*`.
- `DPP_TOP0_*`: top-level DPP control, soft reset, CRC capture, and host-read throttling. Notable configuration fields are clock gating, block soft resets, CRC source/format selection, and CRC masks.
- `DC_PERFMON11_*`: performance monitor counter selection, run/stop control, interrupt state, and counter value registers.
- `CNVC_CFG1_*` and `CNVC_CUR1_*`: converter configuration and cursor registers. Visible fields cover surface pixel format, alpha handling, bypass/crossbar, pre-CSC coefficients, pre-degamma/realpha/dealpha, color keying, and cursor enable/mode/colors.
- `DSCL1_*`: scaler coefficient RAM programming, tap counts, scaling ratios/init fractions, overscan, line-buffer configuration, update state, and scaler/obuf memory power management.

Dependencies and integration role:
- These macros depend on matching register address definitions from companion headers; by themselves they do not identify MMIO addresses.
- They are intended for low-level driver helpers that assemble field values with shifts and masks when writing hardware registers.
- The naming convention encodes block instance and register ownership (`CM0`, `CM1`, `DSCL1`, `CNVC_CFG1`, `DPP_TOP0`, `DC_PERFMON11`), so this file is effectively ABI-relevant hardware metadata for display pipeline programming.
- The repeated `0`/`1` instance families suggest per-pipe replication of the same hardware programming model.

Risks visible in this chunk:
- This is highly repetitive generated content; a single bad mask/shift would silently misprogram hardware and be hard to detect in review.
- Mixed instance prefixes (`CM0` vs `CM1`, `DPP_TOP0` vs `DSCL1`/`CNVC_CFG1`) raise a real risk of using the right field macro with the wrong register base.
- Many registers expose `*_UPDATE_PENDING`, `*_MODE_CURRENT`, and memory power state bits, implying callers must sequence writes carefully and poll status rather than assuming immediate effect.
- LUT/region fields use packed offsets and segment counts; off-by-one or width mistakes would corrupt piecewise-linear gamma/shaper programming.
- The chunk is partial: it begins mid-definition and ends mid-definition, so complete register families and surrounding comments/context are not visible.

Study notes:
- Read this as a schema, not logic: each register appears as paired `SHIFT`/`MASK` definitions for one or more bitfields.
- Start with the higher-level controls (`*_CONTROL`, `*_MODE`, `*_LUT_CONTROL`, `*_MEM_PWR_*`) before diving into the long `RAMA/RAMB_REGION_*` tables.
- The repeated RAMA/RAMB patterns likely represent two banks or curve representations for gamma/shaper-style PWL programming; verify exact semantics in the consuming code, not from this header alone.
- `MODE_CURRENT`, `READ_SEL`, `WRITE_EN_MASK`, `HOST_SEL`, and `UPDATE_PENDING` fields are the best anchors for tracing how driver code performs safe programming sequences.
