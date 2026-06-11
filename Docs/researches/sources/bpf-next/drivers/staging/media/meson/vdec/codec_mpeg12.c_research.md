# Research: sources/bpf-next/drivers/staging/media/meson/vdec/codec_mpeg12.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_mpeg12.c`
- Purpose: MPEG-1/2 codec backend for VDEC_1 firmware, with simple workspace allocation, DAR extraction, recycle signaling, EOS marker support, and threaded ISR completion.
- Important symbols/config: firmware scratch register aliases `MREG_*`, `WORKSPACE_OFFSET`, `codec_mpeg12_update_dar()`, and the minimal EOS sequence `00 00 01 B7`.
- Dependencies/integration: uses DOS register helpers and `amvdec_set_canvases()`, `amvdec_set_par_from_dar()`, `amvdec_dst_buf_done_idx()`.
- Risks: buffer index extraction `((reg & 0xf) - 1) & 7` assumes an 8-entry firmware numbering scheme. The “unclear what this means” guard on `MREG_BUFFEROUT` reflects partially reverse-engineered behavior.
- Study notes: compared with H.264/VP9, this backend is straightforward and mostly thin glue over firmware mailboxes.
