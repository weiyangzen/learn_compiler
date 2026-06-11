# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp8_if.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp8_if.c`
- Purpose: Legacy VP8 decoder with substantial host-side hardware register interaction. It manages segmentation data and coefficient tables directly through mapped VDEC registers in addition to using VPU control calls.
- Important symbols/config: Register offsets (`VP8_SEGID_DRAM_ADDR`, `VP8_HW_VLD_ADDR`, etc.), work-buffer/table sizes, shared `vdec_vp8_vsi`, hardware register bundle `vdec_vp8_hw_reg_base`, and list-managed frame-buffer state in `vdec_vp8_inst`.
- Dependencies: MediaTek VPU calls, direct register I/O (`readl`/`writel`), VDEC register-base helpers, DMA working buffer allocation, and custom free/display/use frame-buffer lists.
- Integration role: Registered as `vdec_vp8_if`; this path is more hardware-coupled than the later request-based decoders and maintains its own decoded/display/free FB bookkeeping instead of leaning on stateless control metadata.
- Risks: Direct register poking and table serialization (`store_dec_table`, `load_dec_table`, segmentation read/write) are hardware-fragile. Frame-buffer list management assumes an available node exists before `list_first_entry()`. Flush/reset behavior moves all in-use buffers to free without extra validation.
- Study notes: The unique parts are `enable_hw_rw_function()` and the segmentation/dec-table save-restore flow around `vpu_dec_start/end`; those explain why this decoder is more complex than H.264 legacy.
