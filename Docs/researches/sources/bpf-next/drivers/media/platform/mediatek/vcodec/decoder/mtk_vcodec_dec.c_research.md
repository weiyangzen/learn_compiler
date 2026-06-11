# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec.c`
- Purpose: high-level V4L2 mem2mem decoder frontend shared by stateful and stateless modes.
- Important symbols: format discovery/selection helpers; `vidioc_decoder_cmd` split between stateful/stateless semantics; `vidioc_vdec_s_fmt()` initializes decoder instance on first OUTPUT format set and propagates stateless resolution metadata; VB2 queue ops (`queue_setup`, `buf_prepare`, `stop_streaming`) and M2M ops (`job_ready`, `job_abort`) are centralized here.
- Dependencies/integration: driven by `mtk_vcodec_dec_pdata`, which supplies control setup, worker, flush, and VB2 ops; interacts with `vdec_if_*` backend hooks for init/params/decode state.
- Risks/study notes: dynamic resolution handling differs sharply between APIs; `job_ready` blocks scheduling when `last_decoded_picinfo` differs from `picinfo`, forcing userspace to acknowledge source-change via STREAMOFF.
