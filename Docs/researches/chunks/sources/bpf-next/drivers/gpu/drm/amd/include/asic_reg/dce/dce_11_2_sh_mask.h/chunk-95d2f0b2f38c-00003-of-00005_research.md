## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h` (chunk)

This chunk is a generated-style register bitfield header for AMD DCE 11.2 display hardware. It defines `#define` constants for bit `MASK` and `SHIFT` pairs, with no executable logic. The visible portion centers on display microcontroller interrupts, DisplayPort/AUX blocks, framebuffer compression, formatters, line buffers, multi-view/mixer plumbing, scalers, and color-management coefficients.

Important symbol groups visible here:
- `DMCU_INTERRUPT_STATUS*`, `DMCU_INTERRUPT_TO_*`, `DMCU_PERFMON_INTERRUPT_*`, `DMCU_DPRX_INTERRUPT_*`: interrupt status, clear, enable, and XIRQ routing for the display microcontroller, including DCFE/DCFEV power/vblank events, perf counters, and DP receiver events.
- `MASTER_COMM_*`, `SLAVE_COMM_*`, `DC_DMCU_SCRATCH`, `DMCU_TEST_DEBUG_*`: mailbox/scratch/debug plumbing between host and DMCU.
- `DP_*`: DP link/video/secondary-data/PHY/AUX-facing control fields, including training, M/N timing, MSE slot allocation, CRC/debug, and secondary packet enables.
- `AUX_*`: AUX engine control/status/data/DPHY tuning/GTC sync error reporting.
- `DVO_*`, `FBC_*`, `FMT_*`, `LB_*`, `LBV_*`, `MVP_*`, `SCL_*`, `SCLV_*`, `COL_MAN_*`, `INPUT_CSC_*`, `PRESCALE_*`: masks for downstream output formatting, compression, line-buffering, stereo/multipipe mixing, scaling, and color conversion.

Dependencies and integration role:
- This header is usable only with matching register address headers and MMIO read/modify/write helpers elsewhere in the AMD DRM driver.
- The naming convention implies consumers build register values as `(value << ...__SHIFT) & ...__MASK` and decode status fields similarly.
- The file is ABI/tooling-relevant because these constants define the hardware programming contract for DCE 11.2 register layouts.

Risks and caveats from this chunk:
- It is mechanically repetitive; correctness depends on exact macro names and paired `MASK`/`SHIFT` usage. A wrong macro silently programs the wrong bits.
- Many interrupt fields use the same bit for `..._OCCURRED` and `..._CLEAR`; callers must understand write-1-to-clear semantics rather than treating them as separate fields.
- The chunk is partial and cut mid-stream: it starts on a truncated macro (`NT_CLEAR_MASK 0x1000`) and ends in the middle of `PRESCALE_VALUES_G__...`, so it should not be treated as a complete view of the header.
- Because there are no enums/types/functions, discoverability is low; study is easier if grouped by hardware block rather than reading linearly.

Study notes:
- Read this as a hardware map, not hand-written logic.
- The most useful pattern is the repeated trio/quartet: status/clear, enable mask, IRQ select, then debug.
- For driver flow tracing, start from a runtime register name in code and come back here only to resolve the exact bitfield constants.
