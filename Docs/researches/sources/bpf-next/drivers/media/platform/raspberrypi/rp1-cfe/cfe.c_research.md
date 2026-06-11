# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe.c

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe.c`
- Purpose: top-level RP1 Camera Front End driver tying together source subdevice discovery, CSI-2 DMA channels, optional PiSP FE processing, V4L2 video/meta nodes, media links, vb2 queues, and interrupt-driven job scheduling.
- Important symbols: `enum node_ids`, `node_desc[]`, `struct cfe_node`, `struct cfe_device`, state-bit helpers (`check_state`, `set_state`, `clear_state`), scheduling helpers (`cfe_check_job_ready()`, `cfe_prepare_next_job()`), IRQ handlers (`cfe_sof_isr()`, `cfe_eof_isr()`, `cfe_isr()`), stream control (`cfe_start_channel()`, `cfe_start_streaming()`), async notifier setup, and media link notification.
- Dependencies: V4L2 async/media-controller/vb2 DMA-contig, debugfs, runtime PM, CSI2/DPHY/FE submodules, tracepoints, and Raspberry Pi FE config/statistics UAPI.
- Integration role: this is the orchestration layer. It registers the video nodes, links them to CSI2 and FE subdevices, derives CSI-2 VC/DT routing from the remote sensor, keeps all enabled nodes buffer-synchronized, and submits combined CSI2/FE work only when every enabled stream has a buffer.
- Risks/study notes: the FS/FE ordering logic is subtle and central; it handles missing/overlapped interrupts and can mark orphaned frames as errors. Visible code risk: `cfe_calc_meta_format_size_bpl()` computes `meta.buffersize` using `f->fmt.pix.bytesperline` rather than `f->fmt.meta.bytesperline`, which looks inconsistent. Visible code risk: `cfe_notify()` skips nodes when `NODE_REGISTERED` is set, which appears inverted if the intent is to deliver events to registered video nodes.
