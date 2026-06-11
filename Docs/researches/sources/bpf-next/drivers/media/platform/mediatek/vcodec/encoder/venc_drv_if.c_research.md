# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_if.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_if.c`
- Purpose: generic encoder dispatch and hardware-power wrapper.
- Important symbols/configuration: `venc_if_init()` chooses H.264 vs VP8 backend by FOURCC; `venc_if_set_param()` serializes backend param updates; `venc_if_encode()` sets `curr_ctx`, powers/clocks hardware, invokes backend encode, then tears power down; `venc_if_deinit()` releases the backend.
- Dependencies: encoder PM helpers, encoder backends, device IRQ/current-context locking.
- Integration role: this is the narrow encoder-side API used by `mtk_vcodec_enc.c`.
- Risks: `curr_ctx` must be accurate for IRQ handler routing. Power-on failure bypasses encode but still requires lock release. There is no explicit per-call timeout here; backends rely on interrupt wait helpers.
- Study notes: unlike decoder init/deinit, this path uses encoder mutexes rather than generic hardware enable/disable wrappers.
