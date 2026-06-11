# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-capture.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-capture.c`
Purpose: implements `rkisp1` mainpath/selfpath video capture: format tables, MI register programming, buffer lifecycle, ISR frame completion, vb2 ops, userspace format ioctls, and capture device registration. Important symbols are `rkisp1_{mp,sp}_fmts`, `struct rkisp1_capture_fmt_cfg`, path-specific ops/config tables, `rkisp1_set_next_buf()`, `rkisp1_handle_buffer()`, and the vb2/pipeline start-stop flow.

Dependencies/integration: relies on `rkisp1-common.h`, MI/ISP register definitions, resizer/ISP subdevices, runtime PM, and shared ISR flow from `rkisp1-dev.c`. Risks/study notes: format support is heavily feature-gated (`MAIN_STRIDE`, `SELF_PATH`, `DMA_34BIT`), Y/C and U/V swap behavior differs by planar/semiplanar/packed formats, and stop is shadow-register synchronized through frame-end IRQs, so timing bugs show up as `stop_timeout` or dropped frames.
