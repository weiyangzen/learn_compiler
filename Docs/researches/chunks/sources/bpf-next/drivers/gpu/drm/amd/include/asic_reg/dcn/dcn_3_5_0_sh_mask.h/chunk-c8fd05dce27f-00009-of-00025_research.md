## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5 register bitfield header. It contains only C preprocessor `#define`s for register field shifts and masks, used to encode/decode MMIO register values for AMD display hardware blocks. The view is partial: it starts in the middle of a `DC_PERFMON11` mask definition and ends mid-`FMT0_FMT_BIT_DEPTH_CONTROL` definitions.

Important visible symbol groups:

- `DC_PERFMON11`, `DC_PERFMON12`, `DC_PERFMON13`: performance monitor counter control, counter state, interrupt status/ack, high/low counter value, count-off control, run-enable start/stop selectors.
- `DPP_TOP2`, `DPP_TOP3`: DPP clock enable/gating, soft reset, CRC control/value, host read rate control.
- `CNVC_CFG2`, `CNVC_CFG3`: converter surface pixel format, alpha plane, format conversion, color keying, alpha LUT, pre-dealpha/realpha, pre-CSC matrix fields, pre-degamma selection, coefficient format.
- `CNVC_CUR2`, `CNVC_CUR3`: cursor enable/mode/color/floating-point scale-bias fields.
- `DSCL2`, `DSCL3`: display scaler coefficient RAM selection/data, scaler mode/taps, 2-tap sharpening, scale ratios/init values, overscan, blanking, recout/MPC sizing, line-buffer memory partitioning, memory power control/status, output buffer control.
- `CM2`, `CM3`: color management bypass/update, post-CSC matrices, gamut remap matrices, bias, gamma correction LUT/index/control, RAM A/B piecewise gamma region programming, HDR multiplier, memory power state, dealpha, coefficient format.
- `FMT0`: beginning of formatter clamp, dynamic expansion, pixel encoding/subsampling, dithering/truncation bit-depth controls.

Dependencies are implicit rather than included in this chunk: these macros are meant to be consumed by AMDGPU/DC register access helpers that combine `*_SHIFT` and `*_MASK` constants when writing fields. The file itself has no functions, types, includes, build rules, or runtime logic visible here.

Integration role: this header is part of the hardware ABI layer between the DRM AMD display driver and DCN 3.5 display engine registers. Higher-level display code can remain symbolic, while this file supplies exact bit positions for each pipe instance and block. The repeated `2`/`3` suffixes show per-pipe or per-instance register field layouts with mostly identical fields across DPP/CNVC/DSCL/CM instances.

Risks:

- Any incorrect mask/shift directly misprograms display hardware, causing display corruption, bad color conversion, broken scaling, missed interrupts, or power-management faults.
- The chunk has repetitive generated definitions; copy/generation mistakes between instance `2` and `3` would be hard to spot manually.
- Several fields are status/ack/update-pending controls; using masks without respecting hardware sequencing could race double-buffered updates.
- Constants use `L` suffix and include high-bit masks such as `0x80000000L`; consumers must use unsigned-safe operations where needed.
- This partial chunk is not standalone because the first and last visible lines are truncated.

Study notes: read these macros by block prefix, then register name, then field name. The paired `__SHIFT` and `_MASK` definitions are intended to isolate fields like `FIELD = (value << SHIFT) & MASK`. The most important conceptual clusters here are performance monitoring, DPP pipe control, color conversion/color management, scaler programming, memory power control, and formatter output precision/dither setup.
