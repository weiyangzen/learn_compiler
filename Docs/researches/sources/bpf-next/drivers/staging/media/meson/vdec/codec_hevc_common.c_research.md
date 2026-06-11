# Research: sources/bpf-next/drivers/staging/media/meson/vdec/codec_hevc_common.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_hevc_common.c`
- Purpose: shared HEVC-style buffer/setup helpers reused by HEVC/VP9 paths, especially for framebuffer compression (FBC), MMU header allocation, parser command tables, and decode-head programming.
- Important symbols/config: `vdec_hevc_parser_cmd[]`; `codec_hevc_setup_decode_head()` configures compressed/uncompressed read mode; `codec_hevc_setup_buffers_*()` programs per-destination-buffer address tables differently for GXBB vs newer GXL+ generations; `codec_hevc_alloc_*` helpers manage FBC and MMU metadata buffers.
- Dependencies/integration: uses `v4l2_m2m_for_each_dst_buf`, vb2 DMA addresses, `hevc_regs.h`, and `codec_hevc_common.h` policy helpers (`codec_hevc_use_fbc/downsample/mmu`).
- Risks: setup functions assume there is at least one ready dst buffer; otherwise the “fill remaining slots with last buffer” logic degenerates to stale/zero addresses. The MMU/FBC policy is intentionally simplistic and tied to helper predicates in the header.
- Study notes: this file is the abstraction layer between generic mem2mem buffers and the HEVC-family hardware address tables; it is reused by VP9 even though the codec syntax is unrelated.
