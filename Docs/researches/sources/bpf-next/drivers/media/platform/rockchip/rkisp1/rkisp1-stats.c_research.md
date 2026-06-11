# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-stats.c

Source group: `group-002207-ae549b6e212a`
Grouped report: `Docs/researches/groups/group-002207-ae549b6e212a_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-stats.c`
Purpose: V4L2 meta-capture node for RKISP1 3A statistics. It queues userspace buffers, gathers hardware measurements in the ISP ISR, writes them into a `struct rkisp1_stat_buffer`, and completes the capture buffer with frame sequence and timestamp.

Important symbols and flow:
- Fixed format only: `V4L2_META_FMT_RK_ISP1_STAT_3A`, buffer size `sizeof(struct rkisp1_stat_buffer)`.
- vb2 queue is `V4L2_BUF_TYPE_META_CAPTURE`, with 2..8 buffers and vmalloc-backed memory.
- Version-specific readers are selected via `rkisp1_v10_stats_ops` / `rkisp1_v12_stats_ops` for AWB, AEC, and histogram extraction.
- `rkisp1_stats_send_measurement()` consumes one queued buffer and conditionally fills AWB, AFM, AE+BLS, and histogram sections according to `isp_ris`.
- `rkisp1_stats_isr()` clears measurement interrupts, checks for residual MIS bits, increments `rkisp1->debug.stats_error` on mismatch, and sends one measurement buffer.

Dependencies and integration:
- Shares register definitions with `rkisp1-regs.h` and operational state with `rkisp1_device`.
- Measurement content depends on ISP blocks being enabled/configured by the params path.

Risks:
- `rkisp1_stats_send_measurement()` does not clear `struct rkisp1_stat_buffer` before OR-ing `meas_type` and writing partial sections; stale bits/data from prior reuse can leak into the next stats payload when not all measurement sources fire.
- `rkisp1_stats_register()` does not check the return value of `rkisp1_stats_init_vb2_queue()`, so vb2 queue initialization failure could go unnoticed here.
- Comments in AWB readers mention concurrent access concerns; the code assumes hardware statistics are stable when read in ISR context, but there is no explicit snapshot buffer at this layer.
- `rkisp1_stats_vb2_stop_streaming()` manually drains at most `RKISP1_ISP_STATS_REQ_BUFS_MAX` entries instead of walking until empty.

Study notes:
- Stats delivery is opportunistic: no free buffer means that frame’s measurements are dropped.
- Version differences are small compared with params.c; this file is mostly register unpacking and queue plumbing.
