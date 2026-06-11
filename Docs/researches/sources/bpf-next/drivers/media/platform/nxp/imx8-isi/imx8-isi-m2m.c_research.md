# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-m2m.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-m2m.c`
Purpose: V4L2 mem2mem front-end for i.MX8 ISI, exposing format negotiation, buffer queues, controls, suspend/resume, and media registration for memory-to-memory scaling/format conversion.

Important symbols/configuration: `mxc_isi_m2m_ctx` holds per-filehandle queue formats, control state, `vb2_lock`, and `chained` status; `mxc_isi_m2m_device_run()` reconfigures the channel on context switches and programs source/destination DMA addresses; `mxc_isi_m2m_vb2_prepare_streaming()` manages runtime PM, pipe acquisition, usage counting, and channel chaining when width exceeds `MXC_ISI_MAX_WIDTH_UNCHAINED`; `mxc_isi_m2m_s_fmt_vid()` propagates output format changes to capture, and capture is downscale-only in `__mxc_isi_m2m_try_fmt_vid()`.

Dependencies/integration: Built on V4L2 mem2mem, vb2 DMA-contig, runtime PM, media controller, and `imx8-isi-core.h` channel helpers such as `mxc_isi_channel_config()`, `*_set_input_format()`, `*_chain()`, `*_release()`. Shares pipe 0 and global `m2m->lock/usage_count/chained_count` across contexts.

Risks: Format setting is asymmetric because output changes always overwrite capture state; correctness depends on strict pairing of `prepare_streaming()`/`unprepare_streaming()` usage counts; `WARN_ON(m2m->usage_count < 0)` shows underflow is a concern; suspend/resume restores only coarse state and forces `last_ctx = NULL`, so reconfiguration timing matters.

Study notes: Read this together with `imx8-isi-video.c` for shared queue/buffer helpers and with the register/header/core code to map `alpha`, flips, chaining, and DMA plane layout to hardware programming.
