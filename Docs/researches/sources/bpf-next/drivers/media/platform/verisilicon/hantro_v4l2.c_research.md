# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_v4l2.c

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_v4l2.c`
- Purpose: V4L2 mem2mem front-end for Hantro codecs. It owns format negotiation, queue setup, buffer validation, stream lifecycle hooks, EOS signaling, and codec/postproc init/teardown dispatch.
- Important symbols: `hantro_get_formats()`, `hantro_get_postproc_formats()`, `hantro_get_default_fmt()`, `hantro_try_fmt()`, `hantro_set_fmt_out()`, `hantro_set_fmt_cap()`, `hantro_reset_raw_fmt()`, `hantro_ioctl_ops`, `hantro_queue_ops`.
- Configuration/state: format choice is driven by `ctx->is_encoder`, `ctx->bit_depth`, `ctx->need_postproc`, `ctx->vpu_src_fmt`, `ctx->vpu_dst_fmt`, and `ctx->dev->variant->{enc_fmts,dec_fmts,postproc_fmts,codec_ops}`. Bit-depth-sensitive raw/postprocessed formats are filtered via `match_depth` and `postprocessed`.
- Dependencies: Linux V4L2 core, vb2, v4l2-mem2mem, control/event APIs, and many Hantro helpers from other files (`hantro_needs_postproc`, postproc init/free, codec-specific MV-size helpers, `hantro_*_dec_init/exit` through variant tables).
- Integration role: this is the policy layer that maps userspace IOCTLs and vb2 callbacks onto hardware-specific variant data and codec ops. `hantro_start_streaming()` selects `ctx->codec_ops` from `codec_mode` and optionally starts postprocessing; `hantro_stop_streaming()` unwinds both.
- Risks: format resets are intentionally aggressive after coded/raw format changes, so caller ordering matters; streaming/buffer-busy checks differ between encoder and decoder and are easy regression points; buffer size accounting adds codec-specific side buffers only when postproc is not used; request/hold-capture-buffer behavior is keyed off FourCC and can silently diverge if new codecs are added. Visible symbol `hanto_postproc_enum_framesizes()` looks suspiciously named relative to `hantro_*` conventions.
- Study notes: follow the decoder/capture vs encoder/output inversion carefully. “coded” is computed as `capture == ctx->is_encoder`, which drives much of the branch structure.
